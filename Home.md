# FindMore 구성 방법
* 오래된 기억을 바탕으로 하여 오류가 있을 수 있음

## 1. 가상 머신 구성

* Google Cloud Platform 사용중
* g1-small(vCPU 1개, 1.7GB 메모리) 이상 권장
* Ubuntu 18.04
* 필요시 방화벽 규칙 변경(http/https, ssh, Django 테스트,MySQL, Jupyter 노트북등)


## 2. 필요 패키지 설치

* 현재 zipline은 python 2.7과 3.5를 지원 - https://github.com/quantopian/zipline
* Ubuntu 18.04 버전에서는 python 3.5를 제공하지 않으므로 별도 repository 추가

<pre>
seungyong@findmore:~$ sudo add-apt-repository ppa:deadsnakes/ppa
seungyong@findmore:~$ sudo apt update
seungyong@findmore:~$ sudo apt upgrade
</pre>

* python 3.5 및 zipline을 위한 패키지 설치 - https://www.zipline.io/install.html

<pre>
seungyong@findmore:~$ sudo apt install python3.5 python3.5-venv python3.5-dev
seungyong@findmore:~$ sudo apt install libatlas-base-dev gfortran pkg-config libfreetype6-dev
</pre>

* 불필요한 패키지 삭제
* 간혹 zipline에 필요한 Cython이 컴파일이 되지 않음

<pre>
seungyong@findmore:~$ sudo apt autoremove
</pre>


## 3. zipline 가상 환경 구성

* python 3.5 가상 환경 생성

<pre>
seungyong@findmore:~$ python3.5 -m venv zipline
seungyong@findmore:~$ source zipline/bin/activate
</pre>

* 가상환경에서 python 모듈 및 zipline 패키지 설치

<pre>
(zipline) seungyong@findmore:~$ pip install --upgrade pip
(zipline) seungyong@findmore:~$ pip install pandas pandas_datareader finance-datareader numpy bs4 matplotlib
(zipline) seungyong@findmore:~$ pip install zipline
</pre>

* zipline 설치 완료 후에, 지원 중단된 API가 있어서 zipline benchmark.py 수정 필요
* https://github.com/quantopian/zipline/issues/2480 참고
* https://github.com/quantopian/zipline/issues/2481 참고
* IEX CLOUD 가입 및 TOKEN 발급 필요 - https://iexcloud.io 

* /home/seungyong/zipline/lib/python3.5/site-packages/zipline/data/benchmark.py

<pre>
#    r = requests.get(
#        'https://api.iextrading.com/1.0/stock/{}/chart/5y'.format(symbol)
#    )

    IEX_TOKEN='pk_xxxxxxxxxxxxxxxxxxxxxxxxxxxx'
    r = requests.get(
        'https://cloud.iexapis.com/stable/stock/{}/chart/5y?token={}'.format(symbol,IEX_TOKEN)
    )
</pre>

## 4. NGINX, uWSGI, Django 설치

<pre>
(zipline) seungyong@findmore:~$ sudo apt install nginx
(zipline) seungyong@findmore:~$ pip install uwsgi
(zipline) seungyong@findmore:~$ pip install Django
</pre>

## 5. Django 프로젝트 및 앱 시작

<pre>
(zipline) seungyong@findmore:~$ django-admin startproject FindMore
(zipline) seungyong@findmore:~$ cd FindMore
(zipline) seungyong@findmore:~/FindMore$ python manage.py startapp mra
(zipline) seungyong@findmore:~/FindMore$ python manage.py startapp bah
(zipline) seungyong@findmore:~/FindMore$ python manage.py startapp sma
</pre>

## 6. 설정 파일 구성 및 소스 코드 업로드

<pre>
seungyong@findmore:~$ sudo cd /etc/nginx/sites-enabled/
seungyong@findmore:~/sites-enabled$ sudo rm default 
seungyong@findmore:~$ sudo cd /etc/nginx/sites-avaiable/
seungyong@findmore:~/sites-avaiable$ sudo mv default default.org
seungyong@findmore:~$ sudo ln -s /home/seungyong/FindMore/FindMore/findmore_nginx.conf /etc/nginx/sites-enabled
seungyong@findmore:~$ cp /etc/nginx/uwsgi_params /home/seungyong/FindMore/FindMore/
</pre>

## 7. NGINX, uwsgi 실행

<pre>
seungyong@findmore:~$ sudo systemctl restart nginx
seungyong@findmore:~$ source /home/seungyong/zipline/bin/activate
(zipline) seungyong@findmore:~$ uwsgi --ini /home/seungyong/FindMore/FindMore/findmore_uwsgi.ini 
</pre>
