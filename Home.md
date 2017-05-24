## Useful commands

### Askbot: gather users with ids
CMD:
```.cmd
for /L %u in (1,1,100) do curl "http://answers.opencv.org/api/v1/users/?sort=recent&page=%u" >> users2.txt
```
Shell:
```.sh
for u in seq 1 100 ; do curl "http://answers.opencv.org/api/v1/users/?sort=recent&&page=$u" ; done >> users2.txt
```
or
```.sh
curl "http://answers.opencv.org/api/v1/users/?page=[1-100]" -o "users-#1.txt"
```

Discussion: https://github.com/opencv-infrastructure/answers.opencv.org/issues/33

Reference: https://askbot.org/doc/api.html

