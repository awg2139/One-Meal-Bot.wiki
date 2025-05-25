# One Meal Bot 


## 기능 개요

**One Meal Bot**은 사용자가 입력한 재료나 키워드 또는 영양소 조건에 따라  
해당 조건과 유사한 음식을 추천해주는 웹 기반 식단 추천 앱입니다.  
Streamlit으로 구현되었으며, 두 가지 모드가 존재합니다:

- **세부사항 사용자입력 기반 추천**: 사용자가 직접 영양소 조건 입력
- **자동맞춤형 추천**: 사용자 신체 정보 기반으로 하루 권장 칼로리를 계산 후 안 먹은 끼니에 맞게 추천

## 주요 기능 요약

기능 / 설명
키워드 검색 / 재료명나 키워드명 입력 시 입력값과 유사한 값으로 필터링하여 표시 
세부사항 필터 / 에너지, 단백질, 지방, 당류, 칼슘, 콜레스테롤 기준으로 유사도 기반 추천 
자동맞춤형 모드 / 사용자 입력 정보로 하루 권장 칼로리 계산 후 끼니별 칼로리 계산 후 자동 분배해서 추천 
버튼 상호관계 / '세부사항'과 '자동맞춤형' 기능 동시에 사용 못하고 세부사항 버튼 누를시 세부사항 입력창만 자동맞춤형도 유사


## 자동맞춤형 계산 방식

**1. BMR(기초대사량) 계산 - Mifflin-St Jeor 공식**
- 남성: `10 * 체중 + 6.25 * 키 - 5 * 나이 + 5`
- 여성: `10 * 체중 + 6.25 * 키 - 5 * 나이 - 161`

**2. 활동지수에 따른 TDEE 계산**
활동량 등급 / 설명 / 곱하는 계수 

 1 / 거의 없음 / 1.2 
 2 / 가벼운 활동 / 1.375 
 3 / 보통 / 1.55 
 4 / 활발함 / 1.725 
 5 / 매우 활발함 / 1.9 

**3. 끼니별 에너지 분배**
- 아침: 28%
- 점심: 38%
- 저녁: 34%
- 사용자가 체크한 "먹은 끼니"는 제외하고 남은 끼니 기준으로 자동 분배


## 사용된 주요 라이브러리

- [Streamlit](https://github.com/streamlit/streamlit) (Apache License 2.0)
- [Pandas](https://github.com/pandas-dev/pandas) (BSD 3-Clause)
- [NumPy](https://github.com/numpy/numpy) (BSD 3-Clause)
- [Scikit-learn](https://github.com/scikit-learn/scikit-learn) (BSD 3-Clause)
- [sklearn-pandas](https://github.com/scikit-learn-contrib/sklearn-pandas) (MIT License)

> 참고: 식품 영양소 데이터는 [공공데이터포털](https://www.data.go.kr)에서 제공하는  
> **전국 통합 식품영양성분정보 표준 데이터셋**을 기반으로 하였습니다.  
> (저작권: 식품의약품안전처 / 출처 명시 조건 하에 자유 이용 가능)


## 프로젝트 구조 (예시)
 `screan.py` : 메인 Streamlit 코드 로직
 `food.csv` : 식품 영양 정보 데이터 
 `README.md` : 프로젝트 설명 
 `LICENSE` : 오픈소스 라이선스 내용 
 `requirements.txt` : 필요한 패키지 목록 
