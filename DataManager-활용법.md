# DataManager 활용법

- **Modify Log** *(최근 수정일: 2022.10.25 AM09:29)*
    
    > **최근 수정일: 2022.10.25 AM09:29**
    DataManager 및 데이터의 분류 & CRUD작업의 수행 방법에 대한 활용법 초안 작성
    > 

**1차 스프린트의 Default 기능 기반으로 작성된 DataManager에 대한 활용법입니다.**

### 유의사항

1. 기본적으로 UI 작성자는 **DataManager에 속한 메소드만 사용**할 수 있습니다
    1. DataManager 내부의 **CoreDataDAO의 프로퍼티 및 메소드는 사용할 수 없습니다**
    2. DataManager 내부의 **DataRepository의 프로퍼티 및 메소드는 사용할 수 없습니다**

---

**초기화 (Initialize)**

```swift
// DataManager.swift line.26 
DataManager.shared.updateRepository()
```

- 초기화 작업은 앱이 실행된 후, 발견하기(Main)의 viewDidLoad에서만 1회성으로 호출할 수 있습니다.

---

**생성 (CREATE)**

```swift
// DataManager.swift line.30
func createMultipleData(infoList: [VideoInfo])
```

| Parameter | Description |
| --- | --- |
| [VideoInfo] | 업로드를 통해 Data화 할 영상 정보에 관한 배열 |
1. CREATE 작업을 위해 넘겨주는 데이터 타입이 **[명시된 VideoInfo의 타입](https://www.notion.so/UI-Data-Structure-21333b0f49b64a0e9fb3f3513fb75eab)과 동일해야 합니다.**
2. CREATE 작업은 기본적으로 **VideoInfo의 배열**을 기반으로 수행됩니다.

---

**분류 (READ)**

**전체 데이터에 대한 분류**

```swift
// DataManager.swift line.22
func sortRepository(filterOption: FilterOption, sortOption: SortOption, orderOption: OrderOption) -> [[VideoInformation]]
```

| Parameter | Description |
| --- | --- |
| filterOption | 모든 동영상, 즐겨찾기, 성공, 실패에 관한 옵션 |
| sortOption | 암장 이름, 암장 방문 날짜에 관한 옵션 |
| orderOption | 오름차순, 내림차순에 관한 옵션 |
1. 전체 데이터에 대해 `새롭게 분류하자` 라는 메소드는 발견하기(Main)의 viewDidAppear에서만 호출해주세요.
2. 해당 메소드는 VideoInformation(CoreData의 Model Class)의 2차원 배열을 반환합니다.
3. 반환하는 2차원 배열은 발견하기(Main)의 뷰를 구성하는 배열이 됩니다.

**일부 데이터에 대한 분류**

```swift
// VideoCollectionViewController+DataSorting.swift line.26
func sortVideoInformation(videoInformation: [VideoInformation], sectionData: SectionData) -> [VideoInformation]
```

| Parameter | Description |
| --- | --- |
| videoInformation | 영상 상세의 Collection View를 구성하는 VideoInformation의 배열 |
| sectionData | 영상 상세의 Collection View를 구성하는 암장의 이름, 방문 날짜 및 영상 분류 기준(filter, sort, order)에 해당하는 값들을 담은 구조체. 이 구조체는 발견하기(Main)으로부터 넘어온다. |
1. 일부 데이터에 대해  `새롭게 분류하자` 라는 메소드는 영상 상세 및 영상 단일뷰에서 수정(Update) 및 삭제(Delete) 작업이 이루어진 경우에만 호출해주세요.
2. 해당 메소드는 DataManager의 메소드가 아닌, VideoCollectionViewController의 Extension입니다.
3. **VideoCollectionViewController에서 선언되어야하는 프로퍼티에 대해서는 작성자 본인과 뷰 담당자 사이의 대화가 필요합니다. @Dodo @레드** 

---

**수정 (UPDATE)**

*::암장 이름 및 방문 날짜 수정::*

```swift
// DataManager.swift line.44
func updateDateAndGymData(videoInformation: VideoInformation, gymVisitDate: Date, gymName: String)
```

| Parameter | Description |
| --- | --- |
| videoInformation | 수정하고자하는 영상 정보 |
| gymVisitDate | 수정될 날짜 (메소드 호출 후 해당 값으로 변경됨) |
| gymName | 수정될 이름 (메소드 호출 후 해당 값으로 변경됨) |
1. 암장 이름 및 방문 날짜는 하나의 시퀀스로 함께 수정됩니다.
2. 만약 두 개의 뷰(방문 날짜 수정, 암장 이름 수정)를 전부 거치지 않는다면 해당 메소드는 호출되지 않아야 합니다.
3. gymVisitDate, gymName은 기본적으로 이전의 값으로 할당되어있습니다. 사용자가 변경하지 않고 두 개의 뷰를 통과 후 닫은 경우, 이는 이전 값으로 재할당됩니다.

*::문제 난이도 및 성패 수정::*

```swift
// DataManager.swift line.46
func updateLevelAndPF(videoInformation: VideoInformation, problemLevel: Int, isSucceeded: Bool)
```

| Parameter | Description |
| --- | --- |
| videoInformation | 수정하고자하는 영상 정보 |
| problemLevel | 수정될 문제 난이도 (메소드 호출 후 해당 값으로 변경됨) |
| isSucceeded | 수정될 성패 여부 (메소드 호출 후 해당 값으로 변경됨) |
1. 문제 난이도 및 성패는 하나의 시퀀스로 함께 수정됩니다.
2. 만약 두 개의 뷰(방문 날짜 수정, 암장 이름 수정)를 전부 거치지 않는다면 해당 메소드는 호출되지 않아야 합니다.
3. gymVisitDate, gymName은 기본적으로 이전의 값으로 할당되어있습니다. 사용자가 변경하지 않고 두 개의 뷰를 통과 후 닫은 경우, 이는 이전 값으로 재할당됩니다.

*::즐겨찾기 상태 수정::*

```swift
// DataManager.swift line.51
// 즐겨찾기 상태 수정
func updateFavorite(videoInformation: VideoInformation, isFavorite: Bool)
```

| Parameter | Description |
| --- | --- |
| videoInformation | 수정하고자하는 영상 정보 |
| isFavorite | 수정될 즐겨찾기 여부 (메소드 호출 후 해당 값으로 변경됨) |
1. 즐겨찾기 여부는 버튼을 클릭한 즉시 반영됩니다.

*::피드백 수정::*

```swift
// DataManager.swift line.56
func updateFeedback(videoInformation: VideoInformation, feedback: String)
```

| Parameter | Description |
| --- | --- |
| videoInformation | 수정하고자하는 영상 정보 |
| feedback | 수정될 피드백 (메소드 호출 후 해당 값으로 변경됨) |
1. 유저가 키보드를 dismiss시킨 시점에 피드백의 수정 후 반영이 이루어집니다.
2. **단, feedback은 String 배열로 저장되는 것이 아닌, String으로 저장되어야합니다.**