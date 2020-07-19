Welcome to the BlockchainSupportProject wiki!

# DApp 기능 설명
## 1. 공통
### 1-1. 비밀번호 변경
  
<img width="180" alt="캡처1" src="https://user-images.githubusercontent.com/43545606/87876408-fc56f200-ca12-11ea-8804-e075ca8823dd.PNG">
  
로그인 후 [ 내 정보 보기 > 비밀번호 변경을 위한 본인 확인 >  새 비밀번호 입력] 하여 비밀번호 변경을 완료한다.

## 2. 후원자
### 2-1. 후원자 회원가입 (registerSupporter.ejs)
  
<img width="350" alt="캡처2" src="https://user-images.githubusercontent.com/43545606/87876409-fd881f00-ca12-11ea-8222-7521a9eac0de.PNG">
  
[로그인 > 회원 가입 > 후원자로 회원가입]

이름, 주민등록번호, 계좌번호, 이메일, 비밀번호, 주소, 전화번호를 입력한다.
 
### 2-2. 블록 구입 (purchaseVoucher.ejs)
  
<img width="350" alt="캡처3" src="https://user-images.githubusercontent.com/43545606/87876410-fe20b580-ca12-11ea-89d6-718e4ec825ad.PNG">
  
[바우처 > 바우처 구매 > 카카오톡 QR코드 결제]

주민등록 번호와 비밀번호를 입력하여 다시 한번 본인 확인 후 원하는 만큼 바우처(블록)를 구매할 수 있다. 블록은 네이버 해피빈과 같은 개념이다.
 
### 2-3. 블록 내역 조회 (beforeShowDoVou.ejs)
  
<img width="500" alt="캡처4" src="https://user-images.githubusercontent.com/43545606/87876414-fe20b580-ca12-11ea-965b-4c4e54d24a32.PNG">
  
[바우처 > 바우처 내역조회]

바우처(블록) 충전/사용 내역을 확인할 수 있다. 블록 수와 거래 시간, 트랜잭션 ID를 확인할 수 있다.
 
### 2-4. 피후원자 보기 (check_Reci.ejs)
  
<img width="500" alt="캡처5" src="https://user-images.githubusercontent.com/43545606/87876416-feb94c00-ca12-11ea-87a3-c28f4d5a299d.PNG">
  
[후원하러 가기 > 피후원자 보기]

피후원자 목록을 확인할 수 있다. 피후원자 정보의 비식별화를 위해 이름을 모두 ‘블록'으로 변경해 주었다. 상세보기 버튼을 클릭하면 피후원자의 정보를 확인할 수 있다. 상세보기 화면 밑에 후원하기 버튼을 눌러 후원할 수 있다.
 
### 2-5. 블록 후원 (donatePage.ejs)
  
<img width="433" alt="캡처6" src="https://user-images.githubusercontent.com/43545606/87876418-ff51e280-ca12-11ea-8689-ed3fd86f1a4d.PNG">
  
예를 들어 위 그림은 김블록 피후원자의 상세보기 창에서 후원하기를 클릭한 화면이다. 주민등록번호와 비밀번호, 그리고 기부할 블록 수를 입력해 후원할 수 있다.
 
### 2-6. 피후원자 추천받기 (before_recom.ejs)
  
<img width="500" alt="캡처7" src="https://user-images.githubusercontent.com/43545606/87876419-ff51e280-ca12-11ea-9c93-4be5c554d51b.PNG">
  
[후원하러 가기 > 피후원자 추천받기]

후원자가 원하는 나이와 직업 조건으로 피후원자를 추천 받을 수 있다.
 
### 2-7. 후원자 내정보수정 (supp_personal_info.ejs)
  
<img width="500" alt="캡처8" src="https://user-images.githubusercontent.com/43545606/87876420-ffea7900-ca12-11ea-955e-d61f1180f7c1.PNG">
  
핸드폰 번호와 주소를 수정할 수 있다.
 
## 3. 피후원자
### 3-1. 피후원자 회원가입 (registerRecipient.ejs)
  
<img width="350" alt="캡처9" src="https://user-images.githubusercontent.com/43545606/87876421-00830f80-ca13-11ea-88df-f469c3a6a70d.PNG">
  
[로그인 > 회원 가입 > 피후원자로 회원가입]

이름, 주민등록번호, 계좌번호, 이메일, 비밀번호, 주소, 전화번호, 직업, 피후원자로 가입 사유(사연)을 입력한다.
 
### 3-2. 승인 여부 확인 (approveStatus.ejs)
  
<img width="500" alt="캡처10" src="https://user-images.githubusercontent.com/43545606/87876422-00830f80-ca13-11ea-8496-23d4678bb176.PNG">
  
[마이페이지 > 승인 여부 확인]

승인 상태를 확인할 수 있다. 보류인 경우 승인 상태가 ‘보류'로 나타난다.
 
### 3-3. 승인 보류시 보류 이유 확인 후 사연 수정 (changeInfo.ejs)
  
<img width="500" alt="캡처11" src="https://user-images.githubusercontent.com/43545606/87876424-011ba600-ca13-11ea-8303-efe415d71705.PNG">
  
[마이페이지 > 내 정보 수정하기]

계좌번호, 핸드폰 번호, 이메일, 주소, 직업, 사연을 수정할 수 있다. 위 그림은 승인된 피후원자이기 때문에 사연은 수정할 수 없다.
 
### 3-4. 바우처 보유/사용 내역 조회 (beforeShowDoVou.ejs)
  
[바우처 사용내역 확인]

후원자의 2-3. 블록 내역 조회와 같다.

## 4. 공공기관
### 4-1. 피후원자 목록 확인
  
<img width="500" alt="캡처12" src="https://user-images.githubusercontent.com/43545606/87876425-011ba600-ca13-11ea-903a-957a8852e815.PNG">
  
[후원자/피후원자 목록 > 피후원자 조회]

공공기관은 피후원자 신청이 승인된 피후원자 목록을 확인할 수 있다. 후원자, 후원기관과 다르게 비식별화되어있지 않은 정보를 확인할 수 있으며, 승인을 취소할 수도 있다.
 
### 4-2. 후원자 목록 확인
  
<img width="500" alt="캡처13" src="https://user-images.githubusercontent.com/43545606/87876426-01b43c80-ca13-11ea-91c2-014a0cf09557.PNG">
  
[후원자/피후원자 목록 > 후원자 조회]

공공기관은 시스템에 등록되어 있는 후원자 목록을 확인할 수 있다.
 
### 4-3. 피후원자 승인/보류/취소
  
<img width="500" alt="캡처14" src="https://user-images.githubusercontent.com/43545606/87876427-024cd300-ca13-11ea-9dc3-438c6254e338.PNG">
<p>
<img width="500" alt="캡처15" src="https://user-images.githubusercontent.com/43545606/87876428-024cd300-ca13-11ea-8b60-37e9191bd246.PNG" title="미승인 피후원자 상세보기">
  
[피후원자 승인]

공공기관은 미승인 피후원자의 목록과 상세 정보를 확인할 수 있다. 이유를 적어 승인을 보류하거나 승인할 수 있다. 승인하는 경우 피후원자의 status가 Y로 변경되며 해당 피후원자의 정보가 비식별화되어 블록체인 상에 저장되며 후원기관과 후원자가 확인할 수 있다.


### 4-4. 사용자별 바우처 이용내역 조회
  
<img width="400" alt="캡처16" src="https://user-images.githubusercontent.com/43545606/87876429-02e56980-ca13-11ea-8635-9f7134415659.PNG">
  
[바우처 내역 조회] 

후원자금 흐름을 감시하기 위해 공공기관은 각 사용자가 구매 혹은 후원하는 데 사용한 블록의 개수 및 내역을 조회할 수 있다. 사용자의 주민등록 번호를 입력하여 원하는 사용자의 바우처 사용 내역을 조회할 수 있다.

## 5. 후원기관
### 5-1. 비식별화된 피후원자 목록 확인
  
<img width="450" alt="캡처18" src="https://user-images.githubusercontent.com/43545606/87876431-04169680-ca13-11ea-8461-28c55b404f76.PNG">
  
[피후원자 목록]

공공기관에서 승인처리한 피후원자의 정보는 비식별화되어 후원기관에 전달된다. [피후원자 목록] 페이지에서 피후원자의 이름이 ‘블록’으로 비식별화 되어 보여진다.

### 5-2. 사용자별 바우처 이용내역 조회
  
<img width="450" alt="캡처19" src="https://user-images.githubusercontent.com/43545606/87876432-04af2d00-ca13-11ea-956d-5a1649da06f8.PNG">
<p>
<img width="550" alt="캡처20" src="https://user-images.githubusercontent.com/43545606/87876433-04af2d00-ca13-11ea-808a-24934c49dbc7.PNG">
  
[바우처 내역 조회]

후원자금 흐름을 감시하기 위해 후원기관은 사용자의 바우처 사용 내역을 조회할 수 있다. [바우처 내역조회] 페이지에서 먼저 조회하고자 하는 사용자의 주민번호를 입력한다. 입력한 주민번호가 저장되어 있는 주민등록번호와 일치하면 이 사용자의 바우처 사용 내역을 나타낸다. 그렇지 않다면 확인할 수 없다.


# 수정 필요

DApp에서 블록체인에 저장된 정보의 키값이 주민등록번호이기 때문에 주민번호를 입력해줘야 하는 단점이 있다. 주민등록번호 대신 개인을 식별할 수 있는 대체키가 필요하다.
