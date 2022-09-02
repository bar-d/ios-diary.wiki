# TroubleShooting

## 1. 키보드 숨기는 기능

### 문제 
- 키보드를 올리는 부분은 구현하였지만 키보드를 내리는 부분을 어떻게 구현할지 모르겠었습니다.  
### 이유 
- 이전 프로젝트에서는 다른 뷰를 클릭할 경우 키보드를 내렸지만, 텍스트 뷰의 제약사항을 safeAreaLayoutGuide로 설정하여 다른 뷰를 클릭할 경우가 없었습니다.  
### 해결 
- TextView의 KeyboardDissmissMode를 .onDrag로 설정하여 텍스트 뷰에서 드래그가 될 경우 키보드가 내려가도록 설정하였습니다.

## 2. TimeInterval 설정

### 문제 
- sample에 있는 시간 정보를 Date타입으로 변경하였음에도 시간이 잘 표현되지 않았습니다.  
### 이유 
- JsonModel에서 createdAt을 TimeIntervalSince1970으로 변형하지 않고, Date타입으로 가져왔었던 부분이 문제였습니다.  
### 해결 
- createdAt을 TimeInterval타입으로 받아와 Date타입으로 변형하여 String값을 반환하는 함수를 TimeInterval에 Extension 해주었습니다.  

## 3. 가로와 세로모드의 셀 높이

### 문제 
- 가로모드에서 셀 높이는 적절한 반면, 가로모드에서는 셀 높이가 작아서 레이블의 텍스트가 찌그러지는 문제가 발생하였습니다.  
### 이유 
- CollectionView에서 Compositional Layout에서 itemSize, groupSize의 height를 ``.fractionalHeight(0.1)`로 설정한 것이 문제였습니다.  
### 해결 
- itemSize와 groupSize의 height를 .absolute(44)로 고정된 높이를 설정해주어 해결되었습니다.  

## 4. 키보드 악세서리 위치

### 문제 
- 사용자 입장에서 오른손으로 핸드폰을 조작하는 경우가 많기에 오른쪽에 버튼이 있는 것이 좋다고 생각하여 오른쪽 끝에 악세사리를 달고 싶었습니다  
이를 위해 제약사항을 걸어보았지만, 해결이 되지 않았습니다.  
### 이유 
- UIToolBar가 기본적으로 UIToolBarItem을 왼쪽부터 추가를 해주기 때문이었습니다.  
### 해결
- barButtonSystemItme인 .flexibleSpace로 비어있는 아이템을 추가해주어 버튼 아이템을 오른쪽으로 옮겨주었습니다  

## 5. KeyboardManager 타입

### 문제 
- 구조체로 KeyboardManager를 구현해주려고하였는데 구조체로 해줄수가 없었습니다  
### 이유 
- 해당 타입 내부에 @objc 함수가 존재하여서 class 타입으로 생성해주어야 하기때문이었습니다.  
### 해결 
- 해당 타입을 class로 변경해주었습니다.  

## 6. 일기를 저장할 때 두 개씩 저장되는 문제

### 문제
- 일기를 저장할 때 두 개씩 저장되는 문제가 발생하였습니다.
### 이유 
- `DiaryEntity` 타입으로 변경한 후에 `update()`의 파라미터로 넣어주었는데 이때 `entity`가 생성되고, `update()` 내에서 또 entity를 생성하여 넣어주는 과정이 중복되어 있었습니다. 
### 해결 
- `update()`의 파라미터를 `Diary`타입으로 받아와서 `entity`를 한 번만 만들어주었습니다.  
`DiaryEntity` 타입으로 설정하는 것이 `coreData`에 올라가는 것( 저장 X, git add와 유사 )임을 알게 되었습니다. 
<br>

## 7. Body를 subtitle로 넣어주기
### 문제
- 일기장 첫 줄이 `title`이 되고, 두 번째 줄이 `subtitle`이 되는데 개행이 여러 번 되어있을 경우 `subtitle`에 공백이 들어가는 문제가 발생하였습니다.   
(메모장 어플에는 몇 번 개행이 되든 두 번째 줄이 `subtitle`이 됩니다.) 또한, 한 줄만 작성할 경우 index범위를 넘는 에러가 발생했습니다.
### 이유 
- `text`에서 `title`을 빼는 과정에서 `split(seperator: "\n")`함수를 통해 `"\n"`이 지워지거나, 한 줄만 작성했을 경우 
### 해결 
- `body`를 받아와서 `UI`로 표현할 때 `body` 값을 `split(seperator: "\n")`함수를 통해 내용이 있을 경우 `subtitle`로 설정하여 메모장 어플 기능과 가장 유사하게 구현 해봤습니다.
<br>

## 8. uuid가 계속 다른 문제
### 문제
- `update()`, `delete()`를 하기 위해 `UUID`를 비교해 같을 경우 수정하도록 구현했는데, `UUID`가 계속 다른 문제가 발생하였습니다.
### 이유 
- `fetch()`를 할 때 `CoreData`에 저장된 데이터를 `[Diary]`타입으로 가져오기 위해 반복문을 사용하여 새로운 `Diary`를 생성하여 반환해주는 형식으로 만들었었습니다.  
 `Diary` 내부에 `UUID`를 계속 선언해주도록 구현하여 `fetch()`를 할 때마다 새로운 `UUID`를 만들어주는 문제가 발생했습니다.
### 해결 
- `fetch()`의 반환 값을 `[Diary]`타입이 아닌 `[DiaryEntity]`으로 변경하여 `CoreData`에 저장된 값을 반환하게 해주었습니다.  
 그리고 `DetialViewController`에서 `uuid`값을 변수로 두어 `delete()`, `update()`를 실행할 때 현재 `uuid`를 넣어주어 같은 `uuid`일 경우 기능이 실행되도록 구현하였습니다.
<br>

## 9. DetailViewController에서 delete or update를 실행할 때 id
### 문제
- ListViewController에서 넘어올 때 id 값을 전역변수(?)로 설정하여 update(), delete()에 파라미터로 넣어주는 방식으로 구현했습니다.   
 물론 private을 붙여주어 은닉화를 해주었지만, 이렇게 저장하여 사용하는 것이 맞는지 더 좋은 방법이 있을지 궁금합니다.
### 이유 

### 해결 

<br>

## 10. SessionProtocol Generic Type
### 문제
- 이미지를 `weatherRequest`를 통해 dataTasking을 해주었더니 response 에러 발생
### 이유 
- sessionProtocol 내부에 해당 데이터를 제이슨 파일로 디코딩해주는 메서드가 있어서 해당 부분에서 response 에러 발생 
### 해결 
- `weatherRequest`의 url을 받아와 `URLSession`으로 작업을 해주고 dataTask 함수 내부 코드 작성
<br>

