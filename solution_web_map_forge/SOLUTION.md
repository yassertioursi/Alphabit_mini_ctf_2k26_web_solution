# Solution for MapForge

## 1. Explore the Application
- Browse the platform and discover two map input methods: Upload and Load Baseline Map.
- ![Step 1: explore app](step1_explore.png)

## 2. Find the Hidden Endpoint
- Intercept requests and identify the `/fetch-map` POST endpoint accepting a `url` parameter.
- ![Step 2: find endpoint](step2_endpoint.png)

## 3. Host a Malicious SVG
- Create an SVG file with an XXE payload that reads `/flag.txt` via an external entity.
- Serve it with `python3 -m http.server 8888`.
- ![Step 3: host svg](step3_hostsvg.png)

## 4. Trigger SSRF → XXE
- Send a POST request to `/fetch-map` with your hosted SVG URL as the `url` value.
- The server fetches your SVG, parses it, and returns the flag in the `title` field.
- ![Step 4: get flag](step4_flag.png)

## Note: 
The local python3 -m http.server may not be reachable by the target server.
Use ngrok to expose your local server (e.g., ngrok http 8888) so the application can fetch the malicious SVG.
