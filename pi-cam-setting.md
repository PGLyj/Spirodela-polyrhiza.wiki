**command** <br><br>
#!/bin/bash <br>
DATE=$(date +"%Y-%m-%d_%H%M") <br>

raspistill -o /home/pi/camera_test/$DATE.jpg <br>