# POST a file
`
#+begin_src http :curl -F file1=@/home/ff/Downloads/art.jpg
POST http://ovz1.j09775017.px7zm.vps.myjino.ru/simple_api/barcodes_only_upload
#+end_src

#+RESULTS:
: HTTP/1.1 200 OK
: Date: Sun, 02 Oct 2022 03:37:33 GMT
: Content-Type: application/json
: Content-Length: 42
: Connection: keep-alive
: Server: Werkzeug/0.16.0 Python/3.7.14
:
: {"id": "aa37e8a77fad4c9d8ad9a1daacbf8ef1"}
`