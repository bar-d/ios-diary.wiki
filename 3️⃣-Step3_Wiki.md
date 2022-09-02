# 일기장 [STEP3] 본프, 바드

안녕하세요 제이슨 ( @ehgud0670 )  🙋🏻‍♂️ bonf (@apwierk2451)와 Bard(@bar-d) 입니다 🤗  
STEP 3 PR 보냅니다 !! 이번에도 잘 부탁드립니다~!! 

---
## 실행영상

|||
|:---:|:---:|
|아이콘이 포함된 일기장 등록|coredata lightweight migration|
| <img src = "https://i.imgur.com/yZtl78O.gif" width="300" height="600">| <img src = "https://i.imgur.com/0Wf8hGh.gif" width="300" height="600"> |


<br>

## 고민한 점 🤔

### 1. SessionProtocol Generic Type
- **문제** : 이미지를 `weatherRequest`를 통해 dataTasking을 해주었더니 response 에러 발생
- **이유** : sessionProtocol 내부에 해당 데이터를 제이슨 파일로 디코딩해주는 메서드가 있어서 해당 부분에서 response 에러 발생 
- **해결** : `weatherRequest`의 url을 받아와 `URLSession`으로 작업을 해주고 dataTask 함수 내부 코드 작성    

<br>

## 궁금한 점 🤔
### 1. 추상화 작업
- **문제** : 고민한 점 1에서처럼 현재 추상화 작업 중에 dataTask부분에서 제이슨 디코딩 부분을 검증하고 있기에 저희가 만들어준 session을 사용하지 않고 기존에 있던 URLSession을 사용해 주었습니다. 
- 제네릭 타입을 사용하지 않고 추상화를 해준다면 이 부분을 해결할 수 있지만 어떠한 방법이 좋은 방법인지 잘 모르겠습니다. 제네릭 타입을 사용하지 않고 `Result<Data, Error>` 타입으로 `SessionProtocol`을 구현해주면, 디코딩 검증 하는 함수를 URLSession 외부에서 해줘도 되지만, 현재 처럼 Result<T, Error> 타입이면 T타입을 디코딩 검증을 통해 반환값을 가져줘야 합니다.
<br> 

```
├── Diary
│   ├── CoreData
│   │   ├── DiaryEntity+CoreDataClass.swift
│   │   └── DiaryEntity+CoreDataProperties.swift
│   ├── Extension
│   │   ├── Array+Extension.swift
│   │   ├── Date+Extension.swift
│   │   ├── ImageView+Extension.swift
│   │   └── TimeInterval+Extension.swift
│   ├── Manager
│   │   ├── DiaryCoreDataManager.swift
│   │   ├── ImageCacheManager.swift
│   │   ├── KeyboardManager.swift
│   │   ├── MockDiaryManager.swift
│   │   ├── PersistentContainerManager.swift
│   │   └── Protocol
│   │       └── DiaryManagable.swift
│   ├── Model
│   │   ├── Diary.swift
│   │   ├── MockData.json
│   │   └── Weather.swift
│   ├── Network
│   │   ├── APIRequest.swift
│   │   ├── NetworkError.swift
│   │   ├── SessionProtocol.swift
│   │   ├── WeatherRequest.swift
│   │   └── WeatherURLSession.swift
│   ├── Protocol
│   │   ├── DataSendable.swift
│   │   └── ReuseIdentifiable.swift
│   ├── Resources
│   │   ├── AppDelegate.swift
│   │   ├── Assets.xcassets
│   │   │   ├── AccentColor.colorset
│   │   │   │   └── Contents.json
│   │   │   ├── AppIcon.appiconset
│   │   │   │   └── Contents.json
│   │   │   ├── Contents.json
│   │   │   └── sample.dataset
│   │   │       ├── Contents.json
│   │   │       └── sample.json
│   │   ├── Base.lproj
│   │   │   └── LaunchScreen.storyboard
│   │   ├── Diary.xcdatamodeld
│   │   │   ├── Diary 2.0.xcdatamodel
│   │   │   │   └── contents
│   │   │   └── Diary.xcdatamodel
│   │   │       └── contents
│   │   ├── Diary.xcmappingmodel
│   │   │   └── xcmapping.xml
│   │   ├── Diary1.0To2.0.xcmappingmodel
│   │   │   └── xcmapping.xml
│   │   ├── Info.plist
│   │   └── SceneDelegate.swift
│   └── Scene
│       ├── DiaryDetail
│       │   ├── Controller
│       │   │   └── DiaryDetailViewController.swift
│       │   └── View
│       │       └── DiaryDetailTextView.swift
│       ├── DiaryList
│       │   ├── Controller
│       │   │   └── DiaryListViewController.swift
│       │   ├── Model
│       │   │   └── Enum
│       │   │       └── Section.swift
│       │   └── View
│       │       └── DiaryListCollectionViewCell.swift
│       └── DiaryRegistration
│           ├── Controller
│           │   └── DiaryRegistrationViewController.swift
│           └── View
│               └── DiaryRegistrationView.swift
```
<br>







