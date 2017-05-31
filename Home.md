Welcome to the darknet wiki!
# 프로젝트
YOLO(You only look once : 실시간 물체 인식) 오픈소스 프로젝트
# 사용한 오픈소스
https://github.com/pjreddie/darknet
# 활용 언어
C, CUDA
# 사용법
* 코드 받기 및 컴파일
$ git clone https://github.com/pjreddie/darknet
$ cd darknet
$ make -j4
* 미리 훈련시켜둔 데이터 다운로드하기
$ wget http://pjreddie.com/media/files/yolo.weights
* 테스트해보자!
$ ./darknet detect cfg/yolo.cfg yolo.weights data/dog.jpg
![](http://blog.naver.com/PostView.nhn?blogId=chandong83&logNo=221000986467&redirect=Dlog&widgetTypeCall=true#)