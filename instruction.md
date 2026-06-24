Read the Apache-style access log at /app/access.log and create a JSON summary report at /app/report.json.

The report must be a valid JSON object with exactly these fields:

1. total_requests: the number of non-empty log lines in /app/access.log.
2. unique_ips: the number of distinct client IP addresses. The client IP is the first whitespace-separated token on each non-empty log line.
3. top_path: the request path that appears most often in quoted HTTP request entries, such as /index.html from "GET /index.html HTTP/1.1".

Count request paths from common HTTP methods including GET, POST, PUT, DELETE, HEAD, and PATCH. Write only the JSON report to /app/report.json; no other output artifact is required.