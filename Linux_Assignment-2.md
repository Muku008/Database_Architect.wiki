# 1.Run a command to display your current working directory path: pwd
<img width="980" height="159" alt="image" src="https://github.com/user-attachments/assets/f8841526-0fb9-4c8a-af04-abd6067a6c1c" />

# 2. Move to /etc and verify your location: cd /etc >> pwd
<img width="963" height="199" alt="image" src="https://github.com/user-attachments/assets/2dbe937a-f710-4b6f-83a2-bfa41c967753" />

# 3. Change your directory from /etc to /usr/bin and confirm using pwd: cd /usr/bin >> pwd
<img width="968" height="317" alt="image" src="https://github.com/user-attachments/assets/03c614e5-fa5c-4f03-abc8-c214d468f936" />

# 4. Move one level up from your current directory: cd ..
<img width="955" height="297" alt="image" src="https://github.com/user-attachments/assets/524b5acd-c731-4cca-9684-b391d494077a" />

# 5. Return to your home directory from anywhere in the filesystem using a single command: cd or cd..
<img width="971" height="446" alt="image" src="https://github.com/user-attachments/assets/19bb64ac-4f80-481a-93f0-488f6a207245" />

# 6. List all files and directories (including hidden ones) in your home directory: ls -al
<img width="956" height="564" alt="image" src="https://github.com/user-attachments/assets/12731ae9-7a35-4542-9d63-dfc726f9e4d3" />

# 7. Display files in long format, showing file permissions, size, and date.
ls -l
<img width="966" height="572" alt="image" src="https://github.com/user-attachments/assets/c68c6a4f-51d1-43a4-a09e-936b540d0d1d" />

# 8. List all files in /var/log sorted by modification time, with the newest first: cd /var/log >> ls -tl
<img width="960" height="575" alt="image" src="https://github.com/user-attachments/assets/10efb0c2-75f3-4ce3-8502-fc6637d0c1b7" />

# 9. Create a directory named backup_files inside home directory: cd >>  mkdir backup_files >> ls-tl
<img width="983" height="343" alt="image" src="https://github.com/user-attachments/assets/d2e5cb01-1cb9-4c6c-8ccb-7c36eded9199" />

# 10. Create a nested directory structure home directory/projects/java/src in a single command.: mkdir -p projects/java/src >> ls -Rl projects
<img width="956" height="579" alt="image" src="https://github.com/user-attachments/assets/eaa407e6-4f8c-43de-a4ce-ff80638afb16" />


# 11. Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory: touch log1.txt log2.txt log3.txt >> ls -tl
<img width="963" height="351" alt="image" src="https://github.com/user-attachments/assets/6471479c-ba2a-4df4-9c19-faf3b7abfa48" />


# 12. Update the modification timestamp of log1.txt without changing its contents: touch log1.txt
<img width="958" height="522" alt="image" src="https://github.com/user-attachments/assets/7ddc8805-4cd8-4815-9e44-2803ca6b2b40" />


# 13. Display the content of the file /etc/oratab on the terminal: cat /etc/oratab
<img width="949" height="564" alt="image" src="https://github.com/user-attachments/assets/68d6e4b7-38d0-4525-ad93-2926bc3ff72b" />


# 14. Combine the content of part1.txt and part2.txt into a new file named final.txt.
?

# 15. Count the number of lines, words, and characters in a file named /var/log: wc /var/log
<img width="968" height="189" alt="image" src="https://github.com/user-attachments/assets/5f4548d5-9d02-4870-877f-34d3d053536d" />

# 16. Display only the number of lines in /etc/services: wc -l /etc/services
<img width="987" height="279" alt="image" src="https://github.com/user-attachments/assets/f490328f-2d6c-4df1-b756-420b7c41f744" />

# 17. Find all lines containing the word “error” inside /var/log: grep error /var/log
<img width="978" height="235" alt="image" src="https://github.com/user-attachments/assets/b6b7c8a0-e08f-45fa-aa12-6275690fe72d" />

# 18. Search recursively for the keyword “error” inside /var/log: grep -R error /var/log
<img width="959" height="564" alt="image" src="https://github.com/user-attachments/assets/1e559c5a-4382-4ceb-b18a-6c82c133b118" />

# 19. Count how many times the word “failed” appears in auth.log: grep failed auth.log | wc -w


# 20. Copy a file named part1.txt from home location to /backup /: cp part1.txt /backup/
<img width="964" height="119" alt="image" src="https://github.com/user-attachments/assets/6fb5cc4a-f988-4fae-bbbf-a232632dfec2" />

# 21. Copy an entire directory /scripts (including its contents) to /backup/scripts/: cp -r f* /scripts/ /backup/scripts/
<img width="964" height="313" alt="image" src="https://github.com/user-attachments/assets/84282407-ea69-4697-b9e6-e734aa60b303" />

# 22. Rename the file part1.txt to data_old.txt: mv part1.txt data_old.txt
<img width="965" height="424" alt="image" src="https://github.com/user-attachments/assets/29af59c5-0694-405b-9e2c-3c917ba5ab79" />


# 23. Move all .txt files from home directory to home directory/backup: mv *.txt /backup/
<img width="961" height="567" alt="image" src="https://github.com/user-attachments/assets/0775aeb3-402e-4e1e-818c-e84f5d21c103" />

# 24: Display the full calendar for the year 2026: cal 2026
<img width="948" height="216" alt="image" src="https://github.com/user-attachments/assets/8d8bc697-b750-4f99-acdb-07198a157bc5" />

# 25. Show the calendar for the current month along with the previous and next month: cal -3
![Uploading image.png…]()

