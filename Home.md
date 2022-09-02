# 일기장 README.md

## 프로젝트 저장소
> 프로젝트 기간: 2022-08-16 ~ 2022-09-02</br>
> 팀원: [바드](https://github.com/bar-d), [본프](https://github.com/apwierk2451)</br>



## 개발자 소개
|바드|본프|
|:---:|:---:|
| <img src = "https://user-images.githubusercontent.com/92622931/185544827-e9f3ca75-1fc0-46b2-a846-2b5d9066a4f9.JPG" width="250" height="250">| <img src = "https://i.imgur.com/ZLDLlML.png" width="250" height="250"> |
|[바드](https://github.com/bar-d)|[본프](https://github.com/apwierk2451)|

## 프로젝트 소개
- 코어 데이터를 이용한 일기장 데이터 관리

## UML
### [ClassDiagram]

## 폴더 구조
```
└── Diary
  ├── Extension
  │   ├── Date+Extension.swift
  │   └── TimeInterval+Extension.swift
  ├── JSONModel
  │   └── JSONModel.swift
  ├── Manager
  │   └── KeyboardManager.swift
  ├── Protocol
  │   └── DataSendable.swift
  ├── Resources
  │   ├── AppDelegate.swift
  │   ├── Assets.xcassets
  │   ├── Info.plist
  │   └── SceneDelegate.swift
  └── Scene
      ├── DiaryDetail
      │   ├── Model
      │   ├── View 
      │   │   └── DiaryDetailTextView.swift
      │   └── Controller
      │       └── DiaryDetailViewController.swift
      ├── DiaryList
      │   ├── Model
      │   │   └── Enum
      │   │       └── Section.swift
      │   ├── View 
      │   │   └── DiaryListCollectionViewCell.swift
      │   └── Controller
      │       └── DiaryListViewController.swift
      └── DiaryRegistration
          ├── Model
          ├── View
          │    └── DiaryRegistrationView.swift
          └── Controller
              └── DiaryRegistrationViewController.swift
```
## 구현화면
|||
|:---:|:---:|
|다크모드 구현|일기장 등록 뷰|
| <img src = "https://i.imgur.com/4jtnPkd.gif" width="300" height="600">| <img src = "https://i.imgur.com/5ChVRpB.gif" width="300" height="600"> |
|일기장 디테일 뷰 키보드|일기장 등록 뷰 키보드|
| <img src = "https://i.imgur.com/s0eAKyv.gif" width="300" height="600">| <img src = "https://i.imgur.com/5ChVRpB.gif" width="300" height="600"> |

||
|:---:|
|일기장 리스트 뷰 오토레이아웃|
| <img src = "https://i.imgur.com/RV2EkpM.gif" width="600" height="600">|
|일기장 디테일 뷰 오토레이아웃|
| <img src = "https://i.imgur.com/g9vHt84.gif" width="600" height="600">|

## [1️⃣ Step1_Wiki](https://github.com/bar-d/ios-diary/wiki/1%EF%B8%8F%E2%83%A3-Step1_Wiki)
## [2️⃣ Step2_Wiki](https://github.com/bar-d/ios-diary/wiki/2%EF%B8%8F%E2%83%A3-Step2_Wiki)
## [3️⃣ Step3_Wiki](https://github.com/bar-d/ios-diary/wiki/3%EF%B8%8F%E2%83%A3-Step3_Wiki)