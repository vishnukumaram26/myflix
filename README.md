import os, html
from urllib.parse import urlparse, parse_qs
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler

# Add your videos here: ("Title", "Google Drive file ID")
MOVIES = [
    ("My First Video", "PASTE_FILE_ID_HERE"),
]

STYLE = """<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{background:#141414;color:#fff;font-family:Arial;margin:0;padding:20px}
h1{color:#e50914}
a{color:#fff;text-decoration:none}
.card{display:inline-block;background:#333;padding:40px 20px;margin:6px;border-radius:8px}
iframe{width:100%;aspect-ratio:16/9;border:0}
</style>"""

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        url = urlparse(self.path)
        if url.path == "/":
            cards = "".join(
                f'<a class="card" href="/watch?id={i}">🎬 {html.escape(t)}</a>'
                for i, (t, _) in enumerate(MOVIES))
            self.send_page("<h1>MyFlix</h1>" + cards)
        elif url.path == "/watch":
            try:
                i = int(parse_qs(url.query)["id"][0])
                if i < 0:
                    raise IndexError
                title, file_id = MOVIES[i]
            except (KeyError, ValueError, IndexError):
                self.send_error(404)
                return
            self.send_page(
                f'<a href="/">← Back</a><h2>{html.escape(title)}</h2>'
                f'<iframe src="https://drive.google.com/file/d/{file_id}/preview" allowfullscreen></iframe>')
        else:
            self.send_error(404)

    def send_page(self, body):
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.end_headers()
        self.wfile.write((STYLE + body).encode())

port = int(os.environ.get("PORT", 8000))
ThreadingHTTPServer(("0.0.0.0", port), Handler).serve_forever()