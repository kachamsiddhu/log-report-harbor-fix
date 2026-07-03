Analyze the access log file.

Create `/app/report.json` containing:

1. total_requests — total number of log entries.
2. unique_ips — number of unique client IP addresses.
3. top_path — most frequently requested path.

Output example:

{
  "total_requests": 6,
  "unique_ips": 2,
  "top_path": "/index.html"
}

Success criteria:

1. /app/report.json exists.
2. The file contains valid JSON.
3. The values are correct.