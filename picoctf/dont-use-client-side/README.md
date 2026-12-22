# picoCTF 2019 — dont-use-client-side

- **Platform:** CyLab Security Academy (picoCTF 2019)
- **Category:** Web Exploitation
- **Difficulty:** Easy
- **Tools Used:** Web Browser (View Page Source / DevTools)

## 1. Challenge Overview

> *"Can you break into this super secure portal?"*

We are given a web login portal asking for credentials. The goal is to bypass or inspect the authentication mechanism and retrieve the flag.

## 2. Initial Analysis

Opening the web page and inspecting its HTML source code (`View Page Source` / Browser DevTools) reveals that credential validation is handled entirely on the **client side** using inline JavaScript.

Instead of sending the input to a backend server for verification, the script compares the user's input against hardcoded 4-character substrings checked in a scrambled order.

## 3. Solution

Since the validation logic and every 4-character segment of the expected value are exposed directly in the page's JavaScript:

1. Locate the client-side verification function in the HTML source code.
2. Identify each 4-character chunk along with its index/position check.
3. Reassemble the chunks in sequential order (like a puzzle) to reconstruct the full flag.

Reassembling all segments in the correct order yields the flag:

```text
academy{*******************}
```

## 4. Key Takeaways & Mitigations

- **Never trust client-side validation for security:** Anything sent to the browser (HTML, CSS, JavaScript) is completely visible and modifiable by the user.
- **Mitigations:**
  - Always perform authentication, authorization, and secret validation on the **server side**.
  - Never hardcode credentials, API keys, or sensitive logic in frontend code.
  - Use client-side validation only for user experience (UX), never as a security control.
