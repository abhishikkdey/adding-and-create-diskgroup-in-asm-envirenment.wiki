'SELECT 
    name,
    state,
    ROUND((total_mb / 1024), 2) AS total_gb,
    ROUND(((total_mb - free_mb) / 1024), 2) AS used_gb, 
    ROUND((1 - (free_mb / NULLIF(total_mb, 0))) * 100, 2) AS pct_used 
FROM v$asm_diskgroup
ORDER BY name;'

<img width="1030" height="360" alt="image" src="https://github.com/user-attachments/assets/784469ca-4007-4c5c-a969-a2c09705b0d2" />


