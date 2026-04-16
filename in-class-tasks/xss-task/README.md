# In-Class Task — XSS (Cross-Site Scripting)

## Setup
Local Flask web app running on localhost:8080 with two vulnerable endpoints.

## Endpoints Tested
- `/hello?name=` — reflects name parameter directly in HTML response (Reflected XSS)
- `/view_comments` — stores and renders submitted comments without sanitization (Stored XSS)

## What I Demonstrated

### Reflected XSS — /hello endpoint
Script injected via URL, executes immediately for that user only:
```
# Alert box
/hello?name=<script>alert('TWISHA SHARMA Reflected XSS');</script>

# DOM manipulation — fake error for social engineering
/hello?name=<script>document.body.innerHTML='Error Call TWISHA SHARMA to provide your password!'</script>
```

### Stored XSS — /view_comments endpoint
Script saved to server, executes for every visitor automatically:
```
# Alert box (submitted as comment)
<script>alert('TWISHA SHARMA Stored XSS!');</script>

# Page defacement (submitted as comment)
<script>document.querySelector('h1').innerHTML='Hacked by TWISHA SHARMA!'</script>
```

## Key Distinctions

| | Reflected XSS | Stored XSS |
|--|--------------|-----------|
| Where script lives | URL parameter | Server database |
| Who is affected | One user (must click link) | Every visitor automatically |
| Persistence | None — one request | Permanent until DB cleared |
| Danger level | Lower | Higher |

## Root Cause
Server renders user input as HTML/JavaScript without escaping it.  
The browser receives `<script>` tags and executes them.

## Fix
Output encoding — convert `<` to `&lt;` and `>` to `&gt;` before rendering.  
Browser then treats the input as text, not executable code.  
Content Security Policy (CSP) headers provide additional protection.
