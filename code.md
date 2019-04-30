## Raspberry Pi camera
### pi_cam.sh
```script 
DATE= $(date +"%Y-%m-%d_%H%M")         # (1) 현재 시간 입력

raspistill -o /home/pi/Pictures/$DATE.jpg  
  
                                       # (2) 라즈베리 카메라를 이용해 사진을 찍고 현재 시간을 파일명으로 저장
```

## temperature Sensor Control & Fan Control
### sensor_temp.py
```python
import os
import glob
import time
import datetime

w1_device_dir = '/sys/bus/w1/devices/'
w1_data_dir = glob.glob(w1_device_dir + '28*')[0]
w1_device_file = w1_data_dir + '/w1_slave'      
                                       # (3)  device 정보가 담긴 경로를 찾아 데이터를 불러오는 과정

def read_temp_raw():
	f= open(w1_device_file, 'r')
	lines= f.readlines()
	f.close()
	return lines
def read_temp():
	lines= read_temp_raw()
	while lines[0].strip()[-3:] != 'YES':
		time.sleep(0.2)
		lines= read_temp_raw()
	equals_pos= lines[1].find('t=')
	if equals_pos != -1:          
		temp_string= lines[1][equals_pos+2:]
		temp_c= float(temp_string) / 1000.0
		temp_f= temp_c * 9.0 / 5.0 +32.0
		return temp_c
                                        # (4) 데이터를 보기 편하게 변환하는 과정
now = datetime.datetime.now()
nowDate = now.strftime('%Y-%m-%d_%H%M')


outfile = open('./Temp.txt','a')                                 
outfile.write('%s : temperature = %f \n'%(nowDate,read_temp()))
time.sleep(1)
outfile.close()
                                        # (5) 변환된 데이터를 텍스트형식으로 저장

print(values)
if values >= 26:
	os.system('sudo hub-ctrl -h 0 -P 2 -p 1')
if values <= 22:                         
	os.system('sudo hub-ctrl -h 0 -P 2 -p 0')
                                         # (6) Fan 전원 제어
```
## Auto Procceding
### crontab -e
```script
* * * * * python /home/pi/script/sensor_temP.py                
0 10,14,18,22 * * * sh /home/pi/script/pi_cam.sh
                                         # (7) 자동으로 시간에 맞춰 script와 python 실행
```