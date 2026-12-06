# Desert-Time
Contador en desarrollo de horas de uso de applicacion (Linux por ahora)

#Codigo (70% IA)

#!/usr/bin/env python3
"""Desert Time - cuánto tiempo usás tus apps (juegos, navegadores, etc.).

  desert_time.py install   -> se instala y arranca solo con tu sesión (systemd --user)
  desert-time open         -> abre la ventana (arranca el registro si no está corriendo)
  desert-time report       -> hoy (también: semana | mes | todo)
  desert-time deps         -> vuelve a ofrecer instalar Qt si dijiste que no
  desert-time daemon       -> corre el registro en primer plano (para probar)
  desert-time uninstall    -> lo detiene y quita el servicio (conserva los datos)

Qué cuenta: apps con lanzador .desktop, juegos de Steam/Proton, Flatpak y AppImages. Lo que no
se detecte lo agregás desde «Detectar apps» o «Añadir» en la ventana.
Para ignorar algo: ~/.config/desert-time/ignore.txt (una palabra por línea).
Si falta Qt (para la ventana propia) te pide permiso antes de instalarlo.
"""
import json, os, re, shlex, shutil, sqlite3, subprocess, sys, threading, time, urllib.parse, urllib.request, webbrowser
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from datetime import date, timedelta
from pathlib import Path

INTERVAL = 10  # segundos entre revisiones
HOME = Path.home()
DB = Path(os.environ.get("XDG_DATA_HOME") or os.environ.get("APPDATA") or HOME / ".local/share") / "desert-time" / "desert-time.db"
EXTRA = HOME / ".config/desert-time/extra.txt"
BIN = HOME / ".local/bin/desert-time"
UNIT = HOME / ".config/systemd/user/desert-time.service"
DESK = HOME / ".local/share/applications/desert-time.desktop"
ICON = HOME / ".local/share/icons/hicolor/scalable/apps/desert-time.svg"
PORT = 8765
URL = f"http://127.0.0.1:{PORT}"
WIN = sys.platform == "win32"
ICONDIR = DB.parent / "icons"
WIN_NAMES = {}
ICON_SVG = ('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" rx="16" fill="#0b0b0b"/>'
            '<g fill="none" stroke="#FFD60A" stroke-linecap="round" stroke-linejoin="round">'
            '<path d="M22 15H42C42 23 36.5 27 34 32C36.5 37 42 41 42 49H22C22 41 27.5 37 30 32C27.5 27 22 23 22 15Z" stroke-width="3"/>'
            '<path d="M17 12H47M17 52H47" stroke-width="4"/><path d="M32 29V40" stroke-width="1.6"/></g>'
            '<path d="M25 18H39C38 22 35.5 25 32 28C28.5 25 26 22 25 18ZM24 49H40C38 45 35 43 32 40C29 43 26 45 24 49Z" fill="#FFD60A"/></svg>')
ICONS, STATE = {}, {"open": []}  # nombre de app -> icono ; apps abiertas ahora
# Lanzadores genéricos: no identifican una app (se usa su primer argumento)
GENERIC = {"flatpak", "sh", "bash", "zsh", "fish", "dash", "env", "xdg-open", "kde-open", "gio",
           "steam-runtime", "proton"}
INTERPRETERS = {"python", "python3", "java", "node", "electron", "wine", "wine64", "wine-preloader",
                "wine64-preloader", "mono", "ruby", "perl"}
WRAP = {"env", "nohup", "setsid", "exec", "nice", "gamemoderun", "mangohud", "prime-run", "taskset",
        "sudo", "gamescope"}
# Cosas del sistema: nunca se ofrecen en el detector
SYSTEM = ("plasma", "kwin", "kded", "kglobal", "kactivity", "ksmserver", "krunner", "kscreen", "kaccess",
          "kiod", "kio", "kcm", "klauncher", "kdeinit", "kwallet", "kdeconnect", "powerdevil", "polkit",
          "xdg-", "org_kde", "org.kde", "xembed", "gmenu", "baloo", "ibus", "fcitx", "xwayland",
          "pipewire", "wireplumber", "at-spi", "dbus", "gvfs", "tracker", "pulse", "systemd",
          "qtwebengine", "crashpad", "chrome-sandbox", "chrome_crash", "bluedevil", "obex", "xsettings",
          "ssh-", "gpg-", "dconf", "geoclue", "colord", "udisks", "upower", "sddm", "startplasma",
          "ksplash", "drkonqi", "klipper", "kdesu", "steamwebhelper", "reaper", "pressure-vessel",
          "desert-time", "apptime")
IGNORE_FILE = HOME / ".config/desert-time/ignore.txt"
IGNORE = ["monitor", "screenshot", "spectacle", "flameshot", "ksnip", "captura", "ksysguard",
          "mission-center", "taskmanager", "nokyan.resources"]
if IGNORE_FILE.exists():  # una palabra por línea; ignora apps cuyo nombre la contenga
    IGNORE += [l.strip().lower() for l in IGNORE_FILE.read_text().splitlines()
               if l.strip() and not l.startswith("#")]


def ignored(text):
    t = text.lower()
    return any(w in t for w in IGNORE)


def is_generic(n):
    return n in GENERIC or n in INTERPRETERS or bool(re.fullmatch(r"python[\d.]*", n))


def sp(text):
    try:
        return shlex.split(text)
    except ValueError:
        return text.split()


def exec_keys(line):
    """Nombres de proceso con los que se reconoce la app de un Exec= de .desktop."""
    parts = [p for p in sp(line) if not re.fullmatch(r"%[a-zA-Z]", p)]
    if any(p.startswith("steam://rungameid") for p in parts):
        return []
    keys, queue = [], [parts]
    while queue:
        p = queue.pop()
        if p and os.path.basename(p[0]) in ("sh", "bash", "zsh", "dash", "fish") and "-c" in p[:-1]:
            queue += [sp(seg) for seg in re.split(r"&&|;|\|\|", p[p.index("-c") + 1]) if seg.strip()]
            continue
        while p and (os.path.basename(p[0]) in WRAP or "=" in p[0]):
            p = p[1:]
        if not p or os.path.basename(p[0]) in ("cd", "export", "set", "xdg-open", "kde-open", "gio", "flatpak"):
            continue
        k = os.path.basename(p[0])
        if is_generic(k):
            args = [x for x in p[1:] if not x.startswith("-") and x.lower() not in ("start", "/unix", "/wait", "/b")]
            k = os.path.basename(args[0]) if args else ""
        if k:
            keys.append(k)
    return keys


def ident(base):
    """(clave, nombres posibles, entorno útil) de un proceso, o None si no tiene comando."""
    cmd = [c.decode(errors="ignore") for c in open(base + "/cmdline", "rb").read().split(b"\0") if c]
    if not cmd:
        return None
    tail = lambda p: re.split(r"[\\/]", p)[-1]
    try:
        exe = os.path.basename(os.readlink(base + "/exe"))
    except OSError:
        exe = ""
    env = {}
    try:
        for e in open(base + "/environ", "rb").read().split(b"\0"):
            k, _, v = e.decode(errors="ignore").partition("=")
            if k in ("APPIMAGE", "SteamGameId", "FLATPAK_ID"):
                env[k] = v
    except OSError:
        pass
    names = {tail(cmd[0]), exe, open(base + "/comm").read().strip()} - {""}
    key = exe or tail(cmd[0])
    if env.get("APPIMAGE"):
        key = tail(env["APPIMAGE"])
        names.add(key)
    elif is_generic(key) or is_generic(tail(cmd[0])):
        args = [a for a in cmd[1:] if not a.startswith("-")]
        key = tail(args[0]) if args else tail(cmd[0])
        names.add(key)
    return key, names, env


def load_apps():
    """Lee los .desktop: devuelve ({ejecutable: nombre}, {flatpak_id: nombre})."""
    if WIN:
        return {}, {}
    dirs = [HOME / ".local/share/applications", Path("/usr/share/applications"),
            Path("/usr/local/share/applications"),
            Path("/var/lib/flatpak/exports/share/applications"),
            HOME / ".local/share/flatpak/exports/share/applications"]
    by_exe, by_flatpak = {}, {}
    for d in filter(Path.is_dir, dirs):
        for f in d.glob("*.desktop"):
            name = cmd = icon = None
            skip = False
            inside = False
            for line in f.read_text(errors="ignore").splitlines():
                line = line.strip()
                if line.startswith("["):
                    inside = line == "[Desktop Entry]"
                    continue
                if not inside or "=" not in line:
                    continue
                k, v = line.split("=", 1)
                if k == "Name":
                    name = v
                elif k == "Icon":
                    icon = v
                elif k == "Exec":
                    cmd = v
                elif k in ("NoDisplay", "Hidden", "Terminal") and v.lower() == "true":
                    skip = True
                elif k == "Type" and v != "Application":
                    skip = True
            if skip or not name or not cmd:
                continue
            if ignored(name + " " + f.stem):
                continue
            ICONS.setdefault(name, icon)
            if os.path.basename(cmd.split()[0]) == "flatpak":
                by_flatpak.setdefault(f.stem, name)
            else:
                for k in exec_keys(cmd):
                    by_exe.setdefault(k, name)
    if EXTRA.exists():
        for line in EXTRA.read_text().splitlines():
            if "=" in line and not line.startswith("#"):
                k, v = line.split("=", 1)
                by_exe[k.strip()] = v.strip()
    by_exe.pop("desert-time", None)
    by_exe.pop("apptime", None)  # que no se cuente a sí mismo
    return by_exe, by_flatpak


def steam_name(appid):
    for root in (HOME / ".local/share/Steam/steamapps", HOME / ".steam/steam/steamapps"):
        f = root / f"appmanifest_{appid}.acf"
        if f.exists():
            m = re.search(r'"name"\s+"([^"]+)"', f.read_text(errors="ignore"))
            if m:
                return m.group(1)
    return f"Juego de Steam {appid}"


def scan(by_exe, by_flatpak):
    """Devuelve el conjunto de aplicaciones abiertas ahora mismo."""
    if WIN:
        return scan_windows()
    found, me = set(), os.getuid()
    table = {**by_exe, **load_custom()}
    for pid in os.listdir("/proc"):
        if not pid.isdigit():
            continue
        base = f"/proc/{pid}"
        try:
            if os.stat(base).st_uid != me:
                continue
            info = ident(base)
            if not info:
                continue
            _, names, env = info
            hit = next((table[n] for n in names if n in table), None)
            gid = env.get("SteamGameId", "0")
            if not hit and gid not in ("", "0"):
                hit = steam_name(gid)
                ICONS.setdefault(hit, f"steam_icon_{gid}")
            if not hit and env.get("FLATPAK_ID"):
                hit = by_flatpak.get(env["FLATPAK_ID"])
            if hit:
                found.add(hit)
        except (OSError, IndexError):
            continue
    return found


def gui_procs(known, by_flatpak):
    """Procesos tuyos con ventana (usan libwayland-client / libxcb / libX11) que todavía no se cuentan."""
    out, me = {}, os.getuid()
    for pid in os.listdir("/proc"):
        if not pid.isdigit():
            continue
        base = f"/proc/{pid}"
        try:
            if os.stat(base).st_uid != me:
                continue
            info = ident(base)
            if not info:
                continue
            key, names, env = info
            if (names & known or key in out or key.lower().startswith(SYSTEM) or ignored(key)
                    or env.get("SteamGameId", "0") not in ("", "0") or env.get("FLATPAK_ID") in by_flatpak):
                continue
            if re.search(r"libwayland-client|libxcb\.so|libX11\.so", open(base + "/maps").read()):
                out[key] = pretty(key)
        except OSError:
            continue
    return out


def scan_windows():
    """Apps con una ventana visible (sin las de Windows ni las suspendidas)."""
    import ctypes
    from ctypes import wintypes
    u, k, dwm = ctypes.windll.user32, ctypes.windll.kernel32, ctypes.windll.dwmapi
    k.OpenProcess.restype = wintypes.HANDLE
    k.CloseHandle.argtypes = [wintypes.HANDLE]
    k.QueryFullProcessImageNameW.argtypes = [wintypes.HANDLE, wintypes.DWORD, wintypes.LPWSTR,
                                             ctypes.POINTER(wintypes.DWORD)]
    pids = set()

    @ctypes.WINFUNCTYPE(wintypes.BOOL, wintypes.HWND, wintypes.LPARAM)
    def cb(hwnd, _):
        cloaked = ctypes.c_int(0)
        dwm.DwmGetWindowAttribute(hwnd, 14, ctypes.byref(cloaked), 4)
        if u.IsWindowVisible(hwnd) and not cloaked.value and u.GetWindowTextLengthW(hwnd) > 0:
            pid = wintypes.DWORD()
            u.GetWindowThreadProcessId(hwnd, ctypes.byref(pid))
            pids.add(pid.value)
        return True

    u.EnumWindows(cb, 0)
    sysdir = os.environ.get("WINDIR", "C:\\Windows").lower()
    found = set()
    for pid in pids:
        h = k.OpenProcess(0x1000, False, pid)
        if not h:
            continue
        buf, n = ctypes.create_unicode_buffer(1024), wintypes.DWORD(1024)
        ok = k.QueryFullProcessImageNameW(h, 0, buf, ctypes.byref(n))
        k.CloseHandle(h)
        path = buf.value
        if ok and not path.lower().startswith(sysdir) and Path(path).stem.lower() != "desert-time":
            found.add(win_name(path))
    return found


def win_name(path):
    """Nombre legible + logo del .exe (se obtienen una sola vez con PowerShell)."""
    if path in WIN_NAMES:
        return WIN_NAMES[path]
    stem = Path(path).stem
    png = ICONDIR / (re.sub(r"[^\w.-]", "_", stem) + ".png")
    ps = ("Add-Type -AssemblyName System.Drawing; $p = '%s'; "
          "[System.Drawing.Icon]::ExtractAssociatedIcon($p).ToBitmap().Save('%s'); "
          "(Get-Item $p).VersionInfo.FileDescription") % (path.replace("'", "''"), str(png).replace("'", "''"))
    name = stem
    try:
        ICONDIR.mkdir(parents=True, exist_ok=True)
        r = subprocess.run(["powershell", "-NoProfile", "-Command", ps], capture_output=True,
                           text=True, timeout=30, creationflags=0x08000000)
        name = (r.stdout.strip().splitlines() or [""])[0].strip() or stem
    except Exception:
        pass
    if png.exists():
        ICONS[name] = str(png)
        (ICONDIR / "map.json").write_text(json.dumps(ICONS))
    WIN_NAMES[path] = name
    return name


def running():
    try:
        urllib.request.urlopen(URL + "/api/settings", timeout=1)
        return True
    except OSError:
        return False


def self_cmd():
    exe = DB.parent / "desert-time.exe"
    if getattr(sys, "frozen", False):
        return [str(exe if WIN and exe.exists() else sys.executable)]
    return [sys.executable, str(Path(__file__).resolve())]


def has_qt():
    import importlib.util as iu
    for b in ("PyQt6", "PySide6"):
        try:
            if iu.find_spec(b + ".QtWebEngineWidgets"):
                return True
        except ImportError:
            pass
    return False


def notify(msg):
    if shutil.which("notify-send"):
        subprocess.run(["notify-send", "-i", "desert-time", "Desert Time", msg])


def ask(msg):
    """Pregunta sí/no con una ventana de KDE/GTK, o en la terminal si no hay otra forma."""
    if shutil.which("kdialog"):
        return subprocess.run(["kdialog", "--title", "Desert Time", "--yesno", msg]).returncode == 0
    if shutil.which("zenity"):
        return subprocess.run(["zenity", "--question", "--title=Desert Time", "--text=" + msg]).returncode == 0
    if sys.stdin and sys.stdin.isatty():
        return input(msg + " [s/N] ").strip().lower() in ("s", "si", "sí", "y", "yes")
    return False


PKGS = {"pacman": ["pacman", "-S", "--needed", "--noconfirm", "python-pyqt6", "python-pyqt6-webengine"],
        "apt-get": ["apt-get", "install", "-y", "python3-pyqt6", "python3-pyqt6.qtwebengine"],
        "dnf": ["dnf", "install", "-y", "python3-pyqt6", "python3-pyqt6-webengine"]}


def ensure_qt():
    """Si falta Qt (la ventana propia), pide permiso y lo instala con el gestor de paquetes."""
    import importlib
    if has_qt():
        return True
    marker = DB.parent / "sin-qt"
    cmd = next((c for m, c in PKGS.items() if shutil.which(m)), None)
    if marker.exists() or not cmd:
        return False
    if not ask("Desert Time necesita Qt WebEngine para abrirse en su propia ventana "
               "(es un paquete grande).\n\n¿Instalarlo ahora con " + cmd[0] + "?\n"
               "Te va a pedir tu contraseña."):
        DB.parent.mkdir(parents=True, exist_ok=True)
        marker.touch()
        return False
    notify("Instalando Qt WebEngine… puede tardar unos minutos.")
    ok = subprocess.run((["pkexec"] if shutil.which("pkexec") else ["sudo"]) + cmd).returncode == 0
    importlib.invalidate_caches()
    if not (ok and has_qt()):
        notify("No se pudo instalar. Probá a mano: sudo " + " ".join(cmd))
        return False
    return True


def qt_window():
    """Ventana propia con Qt WebEngine. Devuelve False si Qt no está instalado."""
    import importlib
    for b in ("PyQt6", "PySide6"):
        try:
            W, E, G, C = (importlib.import_module(f"{b}.{m}")
                          for m in ("QtWidgets", "QtWebEngineWidgets", "QtGui", "QtCore"))
            break
        except ImportError:
            continue
    else:
        return False
    import fcntl
    DB.parent.mkdir(parents=True, exist_ok=True)
    lock = open(DB.parent / "window.lock", "w")
    try:
        fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
    except OSError:
        return True  # ya hay una ventana abierta
    app = W.QApplication(["desert-time"])
    app.setApplicationName("Desert Time")
    G.QGuiApplication.setDesktopFileName("desert-time")  # Wayland: app_id = desert-time.desktop
    app.setWindowIcon(G.QIcon.fromTheme("desert-time"))
    view = E.QWebEngineView()
    view.page().setBackgroundColor(G.QColor("#0b0b0b"))
    view.setWindowTitle("Desert Time")
    view.resize(1040, 780)
    view.load(C.QUrl(URL))
    view.show()
    app.exec()
    return True


def open_ui():
    """Abre Desert Time en su propia ventana; si el registro no corre, lo arranca."""
    if not running():
        subprocess.Popen(self_cmd() + ["daemon"], stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
                         stderr=subprocess.DEVNULL, **({"creationflags": 0x08000208} if WIN else {"start_new_session": True}))
        for _ in range(30):
            time.sleep(0.2)
            if running():
                break
    if not WIN:
        if (has_qt() or ensure_qt()) and qt_window():
            return
        for b in ("chromium", "google-chrome-stable", "google-chrome", "brave", "vivaldi-stable", "microsoft-edge-stable"):
            if shutil.which(b):  # ventana sin pestañas ni barra de direcciones
                subprocess.Popen([b, f"--app={URL}", "--ozone-platform-hint=auto", "--class=desert-time"],
                                 stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
                                 stderr=subprocess.DEVNULL, start_new_session=True)
                return
    webbrowser.open(URL)


RUNKEY = r"Software\Microsoft\Windows\CurrentVersion\Run"


def install_windows():
    import winreg
    if getattr(sys, "frozen", False):
        target = DB.parent / "desert-time.exe"
        DB.parent.mkdir(parents=True, exist_ok=True)
        try:
            if not target.exists() or target.stat().st_size != Path(sys.executable).stat().st_size:
                shutil.copy(sys.executable, target)
        except OSError:
            pass
        cmd = f'"{target}" daemon'
    else:
        cmd = f'"{Path(sys.executable).with_name("pythonw.exe")}" "{Path(__file__).resolve()}" daemon'
    with winreg.CreateKey(winreg.HKEY_CURRENT_USER, RUNKEY) as key:
        winreg.SetValueEx(key, "desert-time", 0, winreg.REG_SZ, cmd)
    print("Listo: Desert Time arrancará solo con Windows.")


def uninstall_windows():
    import winreg
    try:
        with winreg.OpenKey(winreg.HKEY_CURRENT_USER, RUNKEY, 0, winreg.KEY_SET_VALUE) as key:
            winreg.DeleteValue(key, "desert-time")
    except OSError:
        pass
    subprocess.run(["taskkill", "/f", "/im", "desert-time.exe", "/fi", f"PID ne {os.getpid()}"],
                   creationflags=0x08000000)
    print(f"Quitado. Tus datos siguen en {DB.parent}")


def connect():
    DB.parent.mkdir(parents=True, exist_ok=True)
    con = sqlite3.connect(DB)
    con.execute("CREATE TABLE IF NOT EXISTS usage(day TEXT, app TEXT, seconds INTEGER, "
                "PRIMARY KEY(day, app))")
    con.execute("CREATE TABLE IF NOT EXISTS settings(k TEXT PRIMARY KEY, v TEXT)")
    con.execute("CREATE TABLE IF NOT EXISTS custom(name TEXT, key TEXT, PRIMARY KEY(name, key))")
    con.execute("CREATE TABLE IF NOT EXISTS hidden(name TEXT PRIMARY KEY)")
    return con


def daemon():
    try:
        srv = ThreadingHTTPServer(("127.0.0.1", PORT), Handler)
    except OSError:
        return  # ya hay un desert-time corriendo
    threading.Thread(target=srv.serve_forever, daemon=True).start()
    if WIN and (ICONDIR / "map.json").exists():
        ICONS.update(json.loads((ICONDIR / "map.json").read_text()))
    con = connect()
    apps = load_apps()
    last, reloaded = time.monotonic(), time.monotonic()
    while True:
        time.sleep(INTERVAL)
        now = time.monotonic()
        dt = min(int(now - last), INTERVAL * 3)
        last = now
        if now - reloaded > 600:  # releer lanzadores cada 10 min
            apps, reloaded = load_apps(), now
        today = date.today().isoformat()
        found = scan(*apps) - hidden_set()
        STATE["open"] = sorted(found)
        for app in found:
            con.execute("INSERT INTO usage VALUES(?,?,?) ON CONFLICT(day, app) "
                        "DO UPDATE SET seconds = seconds + ?", (today, app, dt, dt))
        con.commit()


def report(period="hoy"):
    days = {"hoy": 1, "semana": 7, "mes": 30, "todo": None}[period]
    since = "0000" if days is None else (date.today() - timedelta(days=days - 1)).isoformat()
    rows = connect().execute("SELECT app, SUM(seconds) FROM usage WHERE day >= ? "
                             "GROUP BY app ORDER BY 2 DESC", (since,)).fetchall()
    hid = hidden_set()
    rows = [r for r in rows if not ignored(r[0]) and r[0] not in hid]
    if not rows:
        print("Todavía no hay datos para ese período.")
    for app, s in rows:
        print(f"{app:<38} {s // 3600:>3}h {s % 3600 // 60:02d}m")


def hidden_set():
    return {r[0] for r in connect().execute("SELECT name FROM hidden")}


def load_custom():
    return {k: n for n, k in connect().execute("SELECT name, key FROM custom")}


def pretty(key):
    k = re.sub(r"(\.appimage|\.x86_64|\.exe|\.sh|\.py|\.jar)+$", "", key, flags=re.I)
    return re.sub(r"[-_]+", " ", k).strip().title() or key


def api_detect():
    by_exe, by_flatpak = load_apps()
    hidden, custom = hidden_set(), load_custom()
    rows, seen = [], set()

    def add(name, key, source, tracked):
        if name not in seen and not ignored(name):
            seen.add(name)
            rows.append({"name": name, "key": key, "source": source, "tracked": tracked})
    if not WIN:
        for key, name in gui_procs(set(by_exe) | set(custom), by_flatpak).items():
            ICONS.setdefault(name, key.lower())
            add(name, key, "abierta ahora · sin contar", False)
    for name in sorted(set(custom.values())):
        add(name, "", "añadida por vos", name not in hidden)
    for name in sorted(set(by_exe.values()) | set(by_flatpak.values())):
        add(name, "", "menú de apps", name not in hidden)
    for (name,) in connect().execute("SELECT DISTINCT app FROM usage ORDER BY app"):
        add(name, "", "con historial", name not in hidden)
    return {"apps": rows}


def api_track(b):
    con = connect()
    if b["on"]:
        con.execute("DELETE FROM hidden WHERE name = ?", (b["name"],))
        if b.get("key"):
            con.execute("INSERT OR IGNORE INTO custom VALUES(?, ?)", (b["name"], b["key"]))
    else:
        con.execute("INSERT OR IGNORE INTO hidden VALUES(?)", (b["name"],))
    con.commit()
    return {"ok": True}


def api_add(b):
    target = os.path.expanduser((b.get("target") or "").strip())
    if not target:
        raise ValueError("Escribí una ruta o el nombre de un proceso.")
    name, keys = (b.get("name") or "").strip(), []
    if target.endswith(".desktop") and os.path.isfile(target):
        txt = open(target, errors="ignore").read()
        m, e, i = (re.search(rf"^{k}=(.+)$", txt, re.M) for k in ("Name", "Exec", "Icon"))
        name = name or (m.group(1).strip() if m else Path(target).stem)
        keys = exec_keys(e.group(1)) if e else []
        if not keys:
            raise ValueError("No pude vincular ese .desktop. Abrí la app y buscala en «Detectar apps».")
        if i:
            ICONS[name] = i.group(1).strip()
    elif os.path.exists(target):
        keys = [os.path.basename(target)]
        name = name or pretty(keys[0])
    else:
        keys = [target]
        name = name or pretty(target)
    con = connect()
    for k in keys:
        con.execute("INSERT OR IGNORE INTO custom VALUES(?, ?)", (name, k))
    con.execute("DELETE FROM hidden WHERE name = ?", (name,))
    con.commit()
    return {"ok": True, "name": name}


def find_icon(icon):
    if not icon:
        return None
    if os.path.isabs(icon):
        return Path(icon) if Path(icon).exists() else None
    dirs = [HOME / ".local/share/icons", Path("/usr/share/icons"),
            HOME / ".local/share/flatpak/exports/share/icons", Path("/var/lib/flatpak/exports/share/icons")]
    c = [f for d in dirs for f in d.glob(f"hicolor/*/apps/{icon}.*")]
    c += list(Path("/usr/share/pixmaps").glob(f"{icon}.*"))
    c = [f for f in c if f.suffix in (".png", ".svg")]
    size = lambda f: int(m.group(1)) if (m := re.search(r"/(\d+)x\d+/", str(f))) else 9999
    return max(c, key=size, default=None)


def api_data(period):
    con = connect()
    days = {"hoy": 1, "semana": 7, "mes": 30, "todo": None}.get(period, 1)
    since = "0000" if days is None else (date.today() - timedelta(days=days - 1)).isoformat()
    apps = [{"app": a, "seconds": n} for a, n in con.execute(
        "SELECT app, SUM(seconds) FROM usage WHERE day >= ? GROUP BY app ORDER BY 2 DESC", (since,))]
    hid = hidden_set()
    apps = [a for a in apps if not ignored(a["app"]) and a["app"] not in hid]
    per = {}
    for d, a, n in con.execute("SELECT day, app, seconds FROM usage"):
        if not ignored(a) and a not in hid:
            per[d] = per.get(d, 0) + n
    ds = [(date.today() - timedelta(days=i)).isoformat() for i in range(13, -1, -1)]
    return {"apps": apps, "daily": [{"day": d, "seconds": per.get(d, 0)} for d in ds],
            "open": STATE["open"]}


class Handler(BaseHTTPRequestHandler):
    def log_message(self, *a):
        pass

    def reply(self, body, ctype="application/json", code=200):
        if not isinstance(body, bytes):
            body = (body if isinstance(body, str) else json.dumps(body)).encode()
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        try:
            self.route()
        except Exception as e:  # nunca cortar la conexión en seco
            self.reply(f"desert-time error: {e!r}", "text/plain; charset=utf-8", 500)

    def route(self):
        u = urllib.parse.urlparse(self.path)
        q = urllib.parse.parse_qs(u.query)
        if u.path == "/api/data":
            self.reply(api_data(q.get("range", ["hoy"])[0]))
        elif u.path == "/api/detect":
            self.reply(api_detect())
        elif u.path == "/api/settings":
            r = connect().execute("SELECT v FROM settings WHERE k='theme'").fetchone()
            self.reply(r[0] if r else "{}")
        elif u.path == "/icon":
            nm = q.get("app", [""])[0]
            f = find_icon(ICONS.get(nm) or nm.lower().replace(" ", "-"))
            if f:
                self.reply(f.read_bytes(), "image/svg+xml" if f.suffix == ".svg" else "image/png")
            else:
                self.reply("", code=404)
        else:
            self.reply(UI_HTML, "text/html; charset=utf-8")

    def do_POST(self):
        data = self.rfile.read(int(self.headers.get("Content-Length", 0))).decode()
        path = urllib.parse.urlparse(self.path).path
        try:
            body = json.loads(data)
            if path == "/api/settings":
                con = connect()
                con.execute("INSERT INTO settings VALUES('theme', ?) ON CONFLICT(k) DO UPDATE SET v = excluded.v", (data,))
                con.commit()
                self.reply({"ok": True})
            elif path == "/api/track":
                self.reply(api_track(body))
            elif path == "/api/add":
                self.reply(api_add(body))
            else:
                self.reply({"error": "ruta desconocida"}, code=404)
        except Exception as e:
            self.reply({"error": str(e)}, code=400)


def migrate_old():
    """Pasa lo de la versión anterior (apptime) a Desert Time sin perder datos."""
    def sh(*cmd):
        try:
            subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
        except OSError:
            pass
    sh("systemctl", "--user", "disable", "--now", "apptime.service")
    sh("pkill", "-f", "apptime daemon")
    old = DB.parent.parent / "apptime"
    if old.is_dir() and not DB.exists():
        DB.parent.mkdir(parents=True, exist_ok=True)
        for f in old.iterdir():
            shutil.move(str(f), DB.parent / f.name)
        if (DB.parent / "apptime.db").exists():
            (DB.parent / "apptime.db").rename(DB)
        old.rmdir()
    cfg = HOME / ".config"
    if (cfg / "apptime").is_dir() and not (cfg / "desert-time").exists():
        (cfg / "apptime").rename(cfg / "desert-time")
    for f in (HOME / ".config/systemd/user/apptime.service", HOME / ".local/share/applications/apptime.desktop",
              HOME / ".local/bin/apptime", HOME / ".local/share/icons/hicolor/scalable/apps/apptime.svg"):
        f.unlink(missing_ok=True)


def install():
    if WIN:
        return install_windows()
    migrate_old()
    here = Path(__file__).resolve()
    BIN.parent.mkdir(parents=True, exist_ok=True)
    if here != BIN.resolve():
        shutil.copy(here, BIN)
    BIN.chmod(0o755)
    ICON.parent.mkdir(parents=True, exist_ok=True)
    ICON.write_text(ICON_SVG)
    DESK.parent.mkdir(parents=True, exist_ok=True)
    DESK.write_text(f"[Desktop Entry]\nType=Application\nName=Desert Time\nComment=Tiempo de uso de tus apps\n"
                    f"Exec={BIN} open\nIcon=desert-time\nCategories=Utility;\n")
    UNIT.parent.mkdir(parents=True, exist_ok=True)
    UNIT.write_text(f"[Unit]\nDescription=Desert Time: tiempo de uso de aplicaciones\n\n"
                    f"[Service]\nExecStart=/usr/bin/python3 {BIN} daemon\nRestart=on-failure\n"
                    f"Nice=10\n\n[Install]\nWantedBy=default.target\n")
    for c in (["daemon-reload"], ["enable", "desert-time.service"], ["restart", "desert-time.service"]):
        subprocess.run(["systemctl", "--user", *c], check=True)
    print(f"Listo. Abrilo desde el menú de apps (Desert Time) o con: {BIN} open")
    (DB.parent / "sin-qt").unlink(missing_ok=True)
    ensure_qt()


def uninstall():
    if WIN:
        return uninstall_windows()
    subprocess.run(["systemctl", "--user", "disable", "--now", "desert-time.service"])
    UNIT.unlink(missing_ok=True)
    DESK.unlink(missing_ok=True)
    print(f"Servicio quitado. Tus datos siguen en {DB}")


UI_HTML = r'''<!doctype html><html lang="es"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Desert Time</title>
<style>
:root{--accent:#FFD60A;--bg:#0b0b0b;--card:#161616;--on:#0b0b0b;--text:#f4f4f4;--mut:#8b8b8b;--line:#ffffff14}
*{box-sizing:border-box;margin:0}
body{background:radial-gradient(800px 420px at 90% -8%,color-mix(in srgb,var(--accent) 16%,transparent),transparent),var(--bg);color:var(--text);font:14px/1.35 Inter,system-ui,sans-serif;min-height:100vh;padding:20px 18px}
.wrap{max-width:820px;margin:auto}
header{display:flex;align-items:center;gap:10px;margin-bottom:16px;flex-wrap:wrap}
header svg{width:34px;height:34px}
h1{font-size:20px;font-weight:800;letter-spacing:.4px}h1 b{color:var(--accent)}
.sp{flex:1}
.tabs{display:flex;gap:3px;background:var(--card);padding:3px;border-radius:11px;border:1px solid var(--line)}
button{font:inherit;cursor:pointer;border:0;color:var(--mut);background:none;padding:6px 12px;border-radius:8px}
button.on{background:var(--accent);color:var(--on);font-weight:700}
.btn{border:1px solid var(--line);background:var(--card);color:var(--text)}.btn:hover{border-color:var(--accent);color:var(--accent)}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px 14px;margin-bottom:10px}
.card h2{font-size:11px;font-weight:600;color:var(--mut);text-transform:uppercase;letter-spacing:1.1px;margin-bottom:6px}
.stats{display:flex;gap:10px}.stats .card{flex:1}
.big{font-size:26px;font-weight:800;color:var(--accent);line-height:1.1}
.top{display:flex;align-items:center;gap:8px;font-weight:700}
.top small{display:block;color:var(--mut);font-weight:400;font-size:12px}
.ico{width:28px;height:28px;border-radius:7px;object-fit:contain;flex:none}
.av{display:grid;place-items:center;background:var(--accent);color:var(--on);font-weight:800;font-size:14px}
#list{max-height:50vh;overflow:auto}
.row{display:grid;grid-template-columns:28px 1fr auto;gap:3px 10px;align-items:center;padding:6px 0;border-top:1px solid var(--line)}
.row:first-child{border-top:0}
.name{font-weight:600;display:flex;align-items:center;gap:7px;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.live{flex:none;width:7px;height:7px;border-radius:50%;background:#3ddc84;animation:p 2s infinite}
@keyframes p{0%{box-shadow:0 0 0 0 #3ddc8499}70%,100%{box-shadow:0 0 0 7px #3ddc8400}}
.t{font-variant-numeric:tabular-nums;font-weight:700;font-size:13px}
.bar{grid-column:2/4;height:4px;background:var(--line);border-radius:9px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--accent);border-radius:9px;transition:width .6s}
.chart{display:flex;align-items:flex-end;gap:6px;height:90px}
.chart div{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;height:100%;gap:4px;color:var(--mut);font-size:10px}
.chart i{width:100%;border-radius:5px 5px 2px 2px;background:var(--accent);opacity:.3;min-height:3px}
.chart .today i{opacity:1}
.empty{color:var(--mut);padding:16px 0;text-align:center}
#panel{display:none}#panel.show{display:block}
.set{display:flex;gap:16px;flex-wrap:wrap;align-items:center}
label{display:flex;align-items:center;gap:8px;color:var(--mut);font-size:13px}
input[type=color]{width:32px;height:32px;border:2px solid var(--line);border-radius:9px;background:none;padding:0;cursor:pointer}
.dot{width:24px;height:24px;border-radius:50%;padding:0;border:2px solid var(--line)}
#drawer{position:fixed;top:0;right:0;bottom:0;width:min(430px,100%);background:var(--card);border-left:1px solid var(--line);padding:16px;transform:translateX(105%);transition:transform .25s;z-index:20;display:flex;flex-direction:column;gap:10px}
#drawer.show{transform:none}
.dh{display:flex;align-items:center;gap:8px}.dh h2{flex:1;font-size:16px;color:var(--text);text-transform:none;letter-spacing:0;margin:0}
input[type=text]{background:var(--bg);border:1px solid var(--line);color:var(--text);border-radius:9px;padding:8px 10px;font:inherit;width:100%}
input[type=text]:focus{outline:0;border-color:var(--accent)}
.addf{display:grid;gap:6px}
#msg{font-size:12px;color:var(--mut);min-height:15px}
#dl{overflow:auto;flex:1}
.drow{display:grid;grid-template-columns:28px 1fr auto;gap:10px;align-items:center;padding:6px 0;border-top:1px solid var(--line)}
.dn{min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-weight:600}.dn small{display:block;color:var(--mut);font-size:11px;font-weight:400}
.sw{width:38px;height:22px;border-radius:12px;background:var(--line);position:relative;padding:0}
.sw::after{content:'';position:absolute;top:3px;left:3px;width:16px;height:16px;border-radius:50%;background:var(--mut);transition:.2s}
.sw.act{background:var(--accent)}.sw.act::after{left:19px;background:var(--on)}
#splash{position:fixed;inset:0;background:var(--bg);z-index:50;display:grid;place-content:center;justify-items:center;gap:12px;transition:opacity .5s}
#splash.out{opacity:0;pointer-events:none}
#splash svg{width:124px;height:124px;color:var(--accent);filter:drop-shadow(0 0 14px color-mix(in srgb,var(--accent) 35%,transparent))}
#splash b{letter-spacing:7px;font-size:15px}#splash small{color:var(--mut)}
.fl,.tp,.bt{transform-box:view-box}
.fl{transform-origin:32px 32px;animation:flip 2.8s infinite}
.tp{transform-origin:32px 32px;animation:top 2.8s infinite linear}
.bt{transform-origin:32px 49px;animation:bot 2.8s infinite linear}
.st{stroke-dasharray:2 3;animation:fall 2.8s infinite linear}
@keyframes flip{0%,76%{transform:rotate(0);animation-timing-function:cubic-bezier(.6,0,.3,1)}92%,100%{transform:rotate(180deg)}}
@keyframes top{0%{transform:scaleY(1);opacity:1}70%{transform:scaleY(0);opacity:1}78%{transform:scaleY(0);opacity:0}78.1%,92%{transform:scaleY(1);opacity:0}98%,100%{transform:scaleY(1);opacity:1}}
@keyframes bot{0%{transform:scaleY(0);opacity:1}70%{transform:scaleY(1);opacity:1}78%{transform:scaleY(1);opacity:0}78.1%,92%{transform:scaleY(0);opacity:0}98%,100%{transform:scaleY(0);opacity:1}}
@keyframes fall{0%{stroke-dashoffset:0;opacity:1}68%{opacity:1}72%,100%{stroke-dashoffset:-25;opacity:0}}
@media(max-width:640px){.stats{flex-direction:column}}
</style>
<div id="splash"><svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round">
<defs><clipPath id="in"><path d="M20 15H44C44 24 37.5 28 34 32C37.5 36 44 40 44 49H20C20 40 26.5 36 30 32C26.5 28 20 24 20 15Z"/></clipPath></defs>
<g clip-path="url(#in)" stroke="none" fill="currentColor"><rect class="tp" x="18" y="15" width="28" height="17"/><path class="bt" d="M18 49H46V47C42 45 36 42 32 38C28 42 22 45 18 47Z"/></g>
<line class="st" x1="32" y1="31" x2="32" y2="40" stroke-width="1.6"/>
<g class="fl"><path d="M20 15H44C44 24 37.5 28 34 32C37.5 36 44 40 44 49H20C20 40 26.5 36 30 32C26.5 28 20 24 20 15Z" stroke-width="3"/><path d="M15 12H49M15 52H49" stroke-width="4"/></g></svg>
<b>DESERT TIME</b><small>cargando…</small></div>
<div class="wrap">
<header>
<svg viewBox="0 0 64 64"><rect width="64" height="64" rx="16" fill="var(--accent)"/><g fill="none" stroke="var(--on)" stroke-linecap="round" stroke-linejoin="round"><path d="M22 15H42C42 23 36.5 27 34 32C36.5 37 42 41 42 49H22C22 41 27.5 37 30 32C27.5 27 22 23 22 15Z" stroke-width="3"/><path d="M17 12H47M17 52H47" stroke-width="4"/><path d="M32 29V40" stroke-width="1.6"/></g><path d="M25 18H39C38 22 35.5 25 32 28C28.5 25 26 22 25 18ZM24 49H40C38 45 35 43 32 40C29 43 26 45 24 49Z" fill="var(--on)"/></svg>
<h1>Desert <b>Time</b></h1><div class="sp"></div>
<div class="tabs" id="tabs"></div>
<button class="btn" id="badd">＋ Añadir</button><button class="btn" id="bdet">⌕ Detectar apps</button><button class="btn" id="gear" title="Personalizar">⚙</button>
</header>
<div class="card" id="panel"><h2>Personalizar</h2><div class="set">
<label><input type="color" id="accent"> Acento</label><label><input type="color" id="bg"> Fondo</label><label><input type="color" id="card"> Tarjetas</label>
<span id="presets" style="display:flex;gap:8px"></span><button class="btn" id="reset">Restablecer</button></div></div>
<div class="stats">
<div class="card"><h2>Tiempo total</h2><div class="big" id="total">–</div></div>
<div class="card"><h2>Más usada</h2><div class="top" id="top">–</div></div>
<div class="card"><h2>Abiertas ahora</h2><div class="big" style="color:var(--text)" id="nopen">0</div></div>
</div>
<div class="card"><h2>Apps</h2><div id="list"></div></div>
<div class="card"><h2>Últimos 14 días</h2><div class="chart" id="chart"></div></div>
</div>
<div id="drawer">
<div class="dh"><h2>Mis apps</h2><button class="btn" id="re" title="Volver a detectar">⟳</button><button class="btn" id="close">✕</button></div>
<div class="addf"><input type="text" id="target" placeholder="Ruta (.desktop, AppImage, ejecutable) o proceso"><input type="text" id="aname" placeholder="Nombre (opcional)"><button class="on" id="doadd">Añadir</button><div id="msg"></div></div>
<input type="text" id="q" placeholder="Buscar en la lista…">
<div id="dl"></div>
</div>
<script>
const $=s=>document.querySelector(s),D={accent:'#FFD60A',bg:'#0b0b0b',card:'#161616'},SPLASH=2800,t0=performance.now();
const P={Amarillo:['#FFD60A','#0b0b0b','#161616'],Naranja:['#FF8A1F','#0c0a09','#1a1512'],Rosa:['#FF4FA3','#0b090b','#181217'],Menta:['#2EE6A6','#080b0a','#111816'],Cian:['#22D3EE','#080a0b','#111619']};
let range='hoy',T={...D},tm,DET=[],first=true;
const j=(u,o)=>fetch(u,o).then(r=>r.json()),post=(u,b)=>j(u,{method:'POST',body:JSON.stringify(b)});
const fmt=s=>{const h=Math.floor(s/3600),m=Math.floor(s%3600/60);return h?`${h}h ${String(m).padStart(2,'0')}m`:m?m+'m':s?'<1m':'0m'};
function apply(){const r=document.documentElement.style,c=T.accent,[R,G,B]=[1,3,5].map(i=>parseInt(c.substr(i,2),16));
 r.setProperty('--accent',c);r.setProperty('--bg',T.bg);r.setProperty('--card',T.card);
 r.setProperty('--on',.299*R+.587*G+.114*B>150?'#0b0b0b':'#fff');for(const k in D)$('#'+k).value=T[k]}
function save(){apply();clearTimeout(tm);tm=setTimeout(()=>post('/api/settings',T),400)}
for(const k in D)$('#'+k).oninput=e=>{T[k]=e.target.value;save()};
Object.entries(P).forEach(([n,[a,b,c]])=>{const x=document.createElement('button');x.className='dot';x.title=n;x.style.background=a;x.onclick=()=>{T={accent:a,bg:b,card:c};save()};$('#presets').append(x)});
$('#reset').onclick=()=>{T={...D};save()};$('#gear').onclick=()=>$('#panel').classList.toggle('show');
[['hoy','Hoy'],['semana','7 días'],['mes','30 días'],['todo','Todo']].forEach(([k,l])=>{const b=document.createElement('button');b.textContent=l;if(k==range)b.className='on';
 b.onclick=()=>{range=k;[...$('#tabs').children].forEach(x=>x.classList.toggle('on',x===b));load()};$('#tabs').append(b)});
const av=n=>{const d=document.createElement('div');d.className='ico av';d.textContent=n[0].toUpperCase();return d};
const icon=n=>{const i=new Image();i.className='ico';i.src='/icon?app='+encodeURIComponent(n);i.onerror=()=>i.replaceWith(av(n));return i};
const el=(c,t)=>{const e=document.createElement('div');e.className=c;if(t!=null)e.textContent=t;return e};
async function load(){
 const d=await j('/api/data?range='+range),tot=d.apps.reduce((a,x)=>a+x.seconds,0),max=d.apps[0]?.seconds||1;
 $('#total').textContent=fmt(tot);$('#nopen').textContent=d.open.length;
 const tp=$('#top'),a0=d.apps[0];tp.innerHTML='';
 if(a0){const s=document.createElement('span'),m=document.createElement('small');s.textContent=a0.app;m.textContent=fmt(a0.seconds);s.append(m);tp.append(icon(a0.app),s)}else tp.textContent='–';
 const L=$('#list');L.innerHTML='';
 if(!d.apps.length)L.innerHTML='<div class="empty">Todavía no hay datos. Usá «Detectar apps» para elegir qué contar.</div>';
 d.apps.forEach(a=>{const r=el('row'),n=el('name',a.app),b=el('bar');
  if(d.open.includes(a.app))n.append(el('live'));
  b.innerHTML=`<i style="width:${a.seconds/max*100}%"></i>`;
  r.append(icon(a.app),n,el('t',fmt(a.seconds)+' · '+Math.round(a.seconds/tot*100)+'%'),b);L.append(r)});
 const mx=Math.max(...d.daily.map(x=>x.seconds),1);
 $('#chart').innerHTML=d.daily.map((x,i)=>`<div class="${i==13?'today':''}" title="${x.day}: ${fmt(x.seconds)}"><i style="height:${Math.max(x.seconds/mx*100,2)}%"></i>${x.day.slice(8)}</div>`).join('');
 if(first){first=false;setTimeout(()=>{$('#splash').classList.add('out')},Math.max(0,SPLASH-(performance.now()-t0)))}
}
const drawer=on=>$('#drawer').classList.toggle('show',on);
async function detect(){$('#msg').textContent='Buscando apps…';DET=(await j('/api/detect')).apps;$('#msg').textContent=DET.length+' apps encontradas';draw()}
function draw(){const q=$('#q').value.toLowerCase(),L=$('#dl');L.innerHTML='';
 DET.filter(a=>a.name.toLowerCase().includes(q)).forEach(a=>{
  const r=el('drow'),n=el('dn',a.name),s=document.createElement('small'),sw=document.createElement('button');
  s.textContent=a.source;n.append(s);sw.className='sw'+(a.tracked?' act':'');
  sw.onclick=async()=>{await post('/api/track',{name:a.name,key:a.key,on:!a.tracked});await detect();load()};
  r.append(icon(a.name),n,sw);L.append(r)})}
$('#bdet').onclick=()=>{drawer(true);detect()};$('#badd').onclick=()=>{drawer(true);$('#target').focus();if(!DET.length)detect()};
$('#close').onclick=()=>drawer(false);$('#re').onclick=detect;$('#q').oninput=draw;
$('#doadd').onclick=async()=>{const r=await post('/api/add',{target:$('#target').value,name:$('#aname').value});
 if(r.error){$('#msg').textContent=r.error;return}
 $('#target').value=$('#aname').value='';await detect();$('#msg').textContent='Añadida: '+r.name;load()};
(async()=>{try{T={...D,...await j('/api/settings')}}catch{}apply();load();setInterval(load,15000)})();
</script>
'''


if __name__ == "__main__":
    cmd = sys.argv[1] if len(sys.argv) > 1 else ("launch" if WIN else "open")
    if cmd == "daemon":
        daemon()
    elif cmd in ("open", "launch"):
        if WIN:
            install_windows()
        open_ui()
    elif cmd == "report":
        report(sys.argv[2] if len(sys.argv) > 2 else "hoy")
    elif cmd == "install":
        install()
    elif cmd == "deps":
        (DB.parent / "sin-qt").unlink(missing_ok=True)
        ensure_qt()
    elif cmd == "uninstall":
        uninstall()
    else:
        print(__doc__)
