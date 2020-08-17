    input : http://localhost:8081/
    "GET / HTTP/1.1"
    code 200

    0:0:0:0:0:0:0:1 - - [17/Aug/2020:13:53:26 +0000] "GET / HTTP/1.1" 200 535 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_4) 
    AppleWebKit/537.36 (KHTML, like Gecko) Chrome/84.0.4147.105 Safari/537.36" 0


***

    input : http://localhost:8081/metrics?pretty=true
    "GET /metrics?pretty=true HTTP/1.1"
    code 200

    0:0:0:0:0:0:0:1 - - [17/Aug/2020:13:53:47 +0000] "GET /metrics?pretty=true HTTP/1.1" 200 18207 "http://localhost:8081/" "Mozilla/5.0 
    (Macintosh; Intel Mac OS X 10_15_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/84.0.4147.105 Safari/537.36" 5018

***

    input : http://localhost:8081/abc
    "GET /abc HTTP/1.1"
    code 404

    0:0:0:0:0:0:0:1 - - [17/Aug/2020:13:55:56 +0000] "GET /abc HTTP/1.1" 404 0 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_4) 
    AppleWebKit/537.36 (KHTML, like Gecko) Chrome/84.0.4147.105 Safari/537.36" 5

