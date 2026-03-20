# Solution for Next Reaction

## 1. Analyze Source Code
- Check `package.json` to identify the versions of React and Next.js used.
- ![Step 1: package.json](step1_packagejson.png)

## 2. Search for Exploit
- Look up public exploits  affecting these versions (found CVE-2025-66478).
- ![Step 2: exploit search](step2_exploitsearch.png)

## 3. Send Exploit Payload
- Craft and send a POST request to `/` with the payload that triggers the vulnerability.
- ![Step 3: send payload](step3_sendpayload.png)

## 4. Retrieve the Flag
- Use the RCE to read `flag.txt` and obtain the flag.
- ![Step 4: get flag](step4_getflag.png)
