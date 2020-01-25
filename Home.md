> (모바일로 보는것을 추천드립니다.)
# 소전툴즈 Wiki

### 목차 
1. 개요
2. 메인메뉴
3. XD 고객센터
4. 소전 클라이언트 자동 압축해제
5. XAPK 자동설치
6. TEXTKR 패쳐
7. 소전사전 포터블
8. 자스런 계산기
9. 소전 군수알리미
10. 소전 군수알리미(패킷)
11. 소전 자동 검열해제 툴
12. 소전 성대패쳐
13. 소전 클라 관리 툴 
14. 참고

## 1. 개요
![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/icon.png)  
이름 : 소전툴즈  
패키지 명 : com.fqxd.gftools  
최신 버전 : 0.5.1 Beta (2020/01/24 기준)  
요구 권한 : 저장용량, 다른 앱 위에 그리기, 알수 없는 앱 설치 등  
라이센스 : GNU LGPL 3.0

## 2. 메인메뉴
![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/main.jpg)

(위에서부터 차례대로)
* XD 고객센터
* 소전 클라이언트 자동 압축해제
* XAPK 자동설치
* TEXTKR 패쳐
* 소전사전 포터블
* 자스런 계산기
* 소전 군수알리미
* 소전 군수알리미(패킷)
* 소전 자동 검열해제 툴
* 소전 성대패쳐
* 업데이트 확인
* 오픈소스 라이센스 정보
* 소전 클라 관리 툴

## 3. XD 고객센터
위치 : [com.fqxd.gftools.MainActivity.java](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/app/src/main/java/com/fqxd/gftools/MainActivity.java)  

~~(이미지 추가바람)~~  
**(!주의 : 해당 기능은 인터넷이 필요합니다)**  
XD 글로벌이 제공하는 고객센터 기능과 동일한 것으로, 한국어는 지원되지 않습니다.  

## 4. 소전 클라이언트 자동 압축해제
위치 : [com.fqxd.gftools.features.DecActivity.java](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/app/src/main/java/com/fqxd/gftools/features/DecActivity.java)

**(!주의 : 이 기능은 저장용량, 알수 없는 앱 설치 권한이 필요합니다.)**  
![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/decom.jpg)

**사용법 :** 
1. "..."을 클릭한다.
2. 원하는 패키지명을 선택한다. 
3. "start patch" 버튼을 누른다.
4. 앱 설치 화면이 나타나면, "설치" 를 눌러 압축해제 클라를 설치해준다.

## 5. XAPK Installer
위치 : [com.fqxd.gftools.features.xapk](https://github.com/choiman1559/Girls-Frontline-Tools/tree/master/app/src/main/java/com/fqxd/gftools/features/xapk)  
  
**(!주의 : 이 기능은 저장용량 권한이 필요합니다.)**  
![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/xapk.png)

**사용법 :** 
1. 원하는 Xapk 파일을 선택한다. 
2. "yes" 버튼을 누른다.
3. "Attention" 이라는 창이 나오면, "Install" 버튼을 누른다.
3. 앱 설치 화면이 나타나면, "설치" 를 눌러 앱을 설치해준다.

## 6. TEXTKR 패쳐
위치 : [com.fqxd.gftools.features.txt](https://github.com/choiman1559/Girls-Frontline-Tools/tree/master/app/src/main/java/com/fqxd/gftools/features/txt)

**(!주의 : 이 기능은 저장용량 권한이 필요합니다.)**
![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/textkr.png)

**사용법 :** 
1. 원하는 *ab 파일을 선택한다. 
2. "..."을 클릭한다.
3. 원하는 패키지명을 선택한다. 
4. "start patch" 버튼을 누른다.

## 7. 소전사전 포터블
위치 : [com.fqxd.gftools.features.gfd](https://github.com/choiman1559/Girls-Frontline-Tools/tree/master/app/src/main/java/com/fqxd/gftools/features/gfd)

![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/gfdlc.jpg)

**사용법 :** 
1. 원하는 정보를 클릭한다.

# 8. 자스런 계산기
위치 : [com.fqxd.gftools.features.JasActivity.java](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/app/src/main/java/com/fqxd/gftools/features/JasActivity.java)  
  
![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/zas.jpg)
  
[참조](https://gall.dcinside.com/mgallery/board/view/?id=micateam&no=836023)  

## 9. 소전 군수알리미  

위치 : [com.fqxd.gftools.alarm.alarm](https://github.com/choiman1559/Girls-Frontline-Tools/tree/master/app/src/main/java/com/fqxd/gftools/alarm/alarm)

![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/alarm.png)

**각 부위별 명칭**  
* (1) 알람 목록
* (2) 선택된 군수지역
* (3) 예상 소요 시간  
* (4) 예상 종료 시각  
* (5) 알람 켜기/끄기
* (6) 알람 자동 보정(개발중)
* (7) 알람 삭제
* (8) 알람 수정
* (9) 알람 추가
* (10) 알람 이름
* (11) 타겟 패키지명
* (12) 지역
* (13) 세부
* (14) 취소
* (15) 저장  

## 10. 소전 군수 알리미(패킷)

위치 : [com.fqxd.gftools.alarm.palarm](https://github.com/choiman1559/Girls-Frontline-Tools/tree/master/app/src/main/java/com/fqxd/gftools/alarm/palarm)

**(!주의 : 이 기능은 저장용량, 다른 앱 위에 그리기 권한이 필요합니다.)**  

![](https://github.com/choiman1559/Girls-Frontline-Tools/blob/master/wiki/palarm.png)

**각 부의 명칭**
* (1) 패킷 수집 VPN On/Off
* (2) 알람 목록
* (3) 선택된 지역
* (4) 예상 소요 시간  
* (5) 예상 종료 시각  
* (6) 알람 삭제
* (7) 패킷 캐쉬 제거
* (8) 알람 리스트 새로고침

**사용 방법 : **  
  
알림 추가시  
1. (1) 을 켠다. 
2. 소전에 로그인한다. 
3. 군수를 시작한다. 
4. "새 군수 확인됨" 이라는 창이 뜨면, 지역을 선택한다. 
5. "확인" 을 누른다. 

알림 삭제시
1. (2)에서 원하는 알림을 선택한다. 
2. (6)을 눌러 삭제한다. 
3. (8)을 눌러 목록을 새로고침한다. 

또는

1. (1)을 켠다. 
2. 소전에 로그인한다. 
3. 군수를 취소한다. 
4. "군수 취소 확인됨" 이라는 창이 뜨면, 원하는 알람을 선택한다. 
5. "완료" 를 누른다. 

## 11. 소전 자동 검열해제 툴  

## 12. 소전 성대패쳐  
[참고](https://gall.dcinside.com/mgallery/board/view/?id=micateam&no=1190178)  
 

## 13. 소전 클라 관리 툴  

## 14. 참고

**패키지명 목록 :**
* 중섭 : com.digitalsky.girlsfrontline.cn.uc  
* 비리섭 : com.digitalsky.girlsfrontline.cn.bili  
* 글섭 : com.sunborn.girlsfrontline.en  
* 일섭 : com.sunborn.girlsfrontline.jp  
* 중섭 : tw.txwy.and.snqx  
* 한섭 : kr.txwy.and.snqx  