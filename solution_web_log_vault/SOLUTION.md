# Solution for LogVault

## 1. Discover Hidden Endpoint
- Enumerate directories using a wordlist like `/usr/share/wordlists/dirb/common.txt`.
- Tools such as **ffuf**, **dirsearch**, or **Burp Intruder** reveal a hidden endpoint `/server-info`.
- The response leaks a debug hint containing the JWT secret.
- ![Step 1: discover endpoint](step1_discover_endpoint.png)

## 2. Extract the JWT Secret
- The `/server-info` response includes a debug hint: `auth_config::logvault_ops_2026`.
- This reveals the JWT signing secret used by the backend.
- ![Step 2: jwt secret leak](step2_jwt_secret.png)

## 3. Forge an Ops JWT
- Create a JWT with the payload `{ "role": "ops" }`.
- Sign it using **HS256** with the leaked secret `logvault_ops_2026`.
- This token grants access to the monitoring API.
- ![Step 3: forge jwt](step3_forge_jwt.png)

## 4. Access the Healthcheck API
- Send a request to `/api/logcheck` with the forged token.
- Public services like `auth` respond normally, confirming the token works.
- ![Step 4: healthcheck api](step4_healthcheck.png)

## 5. Discover the Hidden Sentinel Service
- Inspecting the source code reveals a hidden comment .
- The Base64 string decodes to a note mentioning a **sentinel service**.
- This suggests another internal monitoring service exists.
- ![Step 5: discover sentinel](step5_discover_sentinel.png)

## 6. Attempt Access to the Sentinel Service
- Query the API with `service=sentinel`.
- /api/logcheck?service=sentinel
- The server responds that the sentinel service **is internal and cannot be accessed externally**.
- ![Step 6: sentinel restricted](step6_sentinel_restricted.png)

## 7. Identify SSRF via Proxy Header
- The sentinel service is blocked externally, but we can test whether the backend relies on proxy headers.
- By sending a request with a modified `X-Forwarded-Host` header, we can observe if the server attempts an internal request and  the vault's secret retreived successfully:
- ![Step 7: ssrf exploit](step7_ssrf_exploit.png)




