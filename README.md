import os
import re
import base64
import html
import urllib.parse
from http.server import HTTPServer, BaseHTTPRequestHandler

SERVER_NAME = "MyFlix"
USERNAME = "admin"
PASSWORD = "yourpassword"
PORT = 8000
VIDEO_EXTENSIONS = ('.mp4', '.mkv', '.webm', '.mov', '.avi')

def check_auth(headers):
    auth_header = headers.get('Authorization')
    expected = "Basic " + base64.b64encode(f"{USERNAME}:{PASSWORD}".encode()).decode()
    return auth_header == expected

def require_auth(handler):
    handler.send_response(401)
    handler.send_header('WWW-Authenticate', 'Basic realm="Server"')
    handler.send_header('Content-type', 'text/html')
    handler.end_headers()
    handler.wfile.write(b'Authentication required.')

STYLE = """
<style>
  * { box-sizing:border-box; }
  body { background:#141414; color:#fff; font-family:'Helvetica Neue',Arial,sans-serif; margin:0; }
  header { padding:25px 40px; background:linear-gradient(180deg,#000,rgba(0,0,0,0)); position:sticky; top:0; z-index:10; }
  header h1 { margin:0; color:#e50914; font-size:30px; letter-spacing:1px; }
  .row-title { padding:0 40px; font-size:20px; margin:30px 0 10px; }
  .row { display:flex; overflow-x:auto; gap:12px; padding:0 40px 20px; scrollbar-width:thin; }
  .card { flex:0 0 auto; width:180px; height:260px; background:linear-gradient(135deg,#333,#1a1a1a);
          border-radius:6px; display:flex; align-items:flex-end; cursor:pointer; text-decoration:none;
          color:#fff; transition:transform .25s ease, box-shadow .25s ease; position:relative; overflow:hidden; }
  .card:hover { transform:scale(1.12); box-shadow:0 10px 25px rgba(0,0,0,.6); z-index:5; }
  .card .icon { position:absolute; top:40%; left:50%; transform:translate(-50%,-50%); font-size:48px; opacity:.5; }
  .card .label { background:rgba(0,0,0,.75); width:100%; padding:10px; font-size:13px; word-break:break-word; }
  a.back { color:#aaa; text-decoration:none; padding:20px 40px; display:inline-block; }
  .playerwrap { padding:30px 40px; }
  video { width:100%; max-width:1000px; border-radius:8px; background:#000; }
</style>
"""

def render_home(files):
    cards = ""
    for f in files:
        safe_name = html.escape(f)
        encoded = urllib.parse.quote(f)
        cards += f"""
        <a class="card" href="/watch?file={encoded}">
          <div class="icon">🎬</div>
          <div class="label">{safe_name}</div>
        </a>"""
    return f"""
    <html><head><title>{SERVER_NAME}</title>{STYLE}</head>
    <body>
      <header><h1>{SERVER_NAME}</h1></header>
      <div class="row-title">My Library</div>
      <div class="row">{cards}</div>
    </body></html>
    """

def render_player(filename):
    safe_name = html.escape(filename)
    encoded = urllib.parse.quote(filename)
    return f"""
    <html><head><title>{safe_name}</title>{STYLE}</head>
    <body>
      <a class="back" href="/">&larr; Back to {SERVER_NAME}</a>
      <div class="playerwrap">
        <h2>{safe_name}</h2>
        <video controls autoplay>
          <source src="/stream?file={encoded}">
        </video>
      </div>
    </body></html>
    """

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if not check_auth(self.headers):
            require_auth(self)
            return

        parsed = urllib.parse.urlparse(self.path)
        path = parsed.path
        query = urllib.parse.parse_qs(parsed.query)

        if path == "/":
            files = [f for f in os.listdir('.') if f.lower().endswith(VIDEO_EXTENSIONS)]
            self._send_html(render_home(files))

        elif path == "/watch":
            filename = query.get('file', [''])[0]
            self._send_html(render_player(filename))

        elif path == "/stream":
            self._stream_video(query.get('file', [''])[0])

        else:
            self.send_response(404)
            self.end_headers()

    def _send_html(self, body):
        body = body.encode('utf-8')
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()
        self.wfile.write(body)

    def _stream_video(self, filename):
        if not os.path.isfile(filename):
            self.send_response(404)
            self.end_headers()
            return

        file_size = os.path.getsize(filename)
        range_header = self.headers.get('Range')

        if range_header:
            match = re.match(r'bytes=(\d+)-(\d*)', range_header)
            start = int(match.group(1))
            end = int(match.group(2)) if match.group(2) else file_size - 1
            length = end - start + 1

            self.send_response(206)
            self.send_header('Content-type', 'video/mp4')
            self.send_header('Accept-Ranges', 'bytes')
            self.send_header('Content-Range', f'bytes {start}-{end}/{file_size}')
            self.send_header('Content-Length', str(length))
            self.end_headers()

            with open(filename, 'rb') as f:
                f.seek(start)
                remaining = length
                while remaining > 0:
                    chunk = f.read(min(65536, remaining))
                    if not chunk:
                        break
                    self.wfile.write(chunk)
                    remaining -= len(chunk)
        else:
            self.send_response(200)
            self.send_header('Content-type', 'video/mp4')
            self.send_header('Accept-Ranges', 'bytes')
            self.send_header('Content-Length', str(file_size))
            self.end_headers()
            with open(filename, 'rb') as f:
                while True:
                    chunk = f.read(65536)
                    if not chunk:
                        break
                    self.wfile.write(chunk)

if __name__ == '__main__':
    server = HTTPServer(('0.0.0.0', PORT), Handler)
    print(f"{SERVER_NAME} running on port {PORT}...")
    server.serve_forever()
