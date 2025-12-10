This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

## Use react2shell-scanner for detecting CVE-2025-55182 and CVE-2025-66478 in Next.js applications using React Server Components.

https://github.com/assetnote/react2shell-scanner

## Poofs that scanner works

# Test vulnerable host
py scanner.py -u http://localhost:3000 --safe-check --verbose

# Response should be:
brought to you by assetnote

[*] Loaded 1 host(s) to scan
[*] Using 10 thread(s)
[*] Timeout: 10s
[*] Using safe side-channel check
[!] SSL verification disabled

[VULNERABLE] http://localhost:3000 - Status: 500
  Response snippet:
    HTTP/1.1 500 Internal Server Error
    Vary: RSC, Next-Router-State-Tree, Next-Router-Prefetch, Next-Router-Segment-Prefetch, Accept-Encoding
    Cache-Control: no-store, must-revalidate
    X-Powered-By: Next.js
    Content-Type: text/x-component
    Content-Encoding: gzip
    Date: Wed, 10 Dec 2025 11:30:45 GMT
    Connection: keep-alive
    Keep-Alive: timeout=5
    Transfer-Encoding: chunked
	
## Apply npx fix-react2shell-next

# Response should be:

brought to you by assetnote

[*] Loaded 1 host(s) to scan
[*] Using 10 thread(s)
[*] Timeout: 10s
[*] Using safe side-channel check
[!] SSL verification disabled

[NOT VULNERABLE] http://localhost:3000 - Status: 200
  Response snippet:
    HTTP/1.1 200 OK
    Vary: RSC, Next-Router-State-Tree, Next-Router-Prefetch, Next-Router-Segment-Prefetch, Accept-Encoding
    Cache-Control: no-store, must-revalidate
    link: </next.svg>; rel=preload; as="image", </_next/static/css/app/layout.css?v=1765366008825>; rel=preload; as="style"
    X-Powered-By: Next.js
    Content-Type: text/html; charset=utf-8
    Content-Encoding: gzip
    Date: Wed, 10 Dec 2025 11:26:49 GMT
    Connection: keep-alive
    Keep-Alive: timeout=5