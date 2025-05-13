# ack crawler

* dependencies

```bash
$ uv sync
```

* run

```bash
$ uv run main.py
```

## data structure

* root

```
data['settings']
```

* 견종이름

```
견종이름 = data['settings']['current_breed']
```

* 견종 정보

높이 단위: inchs
몸무게 단위: pounds

```
나라 = data['settings']['basics'][견종이름]['origin']

발견연도 = data['settings']['basics'][견종이름]['year_recognized']

수명 = data['settings']['basics'][견종이름]['life_expectancy']

최소 높이(female) = data['settings']['standards'][견종이름]['height_min_f']
최대 높이(female) = data['settings']['standards'][견종이름]['height_max_f']
최소 몸무게(female) = data['settings']['standards'][견종이름]['weight_min_f']
최대 몸무게(female) = data['settings']['standards'][견종이름]['weight_max_f']

최소 높이(male) = data['settings']['standards'][견종이름]['height_min_f']
최대 높이(male) = data['settings']['standards'][견종이름]['height_max_f']
최소 몸무게(male) = data['settings']['standards'][견종이름]['weight_min_f']
최대 몸무게(male) = data['settings']['standards'][견종이름]['weight_max_f']

사이즈 = data['settings']['standards'][견종이름]['size']

견종정보 = data['settings']['description'][견종이름]['akc_org_about']
```

* 건강정보

권장하는 건강 검사는 | 로 구분되어짐

```
건강정보 = data['settings']['health'][견종이름]['mp_health']

권장하는 건강 검사 = data['settings']['health'][견종이름]['tests_pipe_delimited_list']
```

* 특성 & 기질 정보

기질은 | 로 구분되어짐 

특성은 dict 타입으로 특성이름을 키로 가진다.

```
기질 = data['settings']['traits'][견종이름]['temperament']

특성{
    selected,
    choices,
    score,
    traits_url,
    traits,
    description,
    breed_group,
    type,
    low_value_1,
    middle_value_3,
    high_value_5,
} data['settings']['traits'][견종이름][adaptability_level, affectionate_with_family 등 특성 명칭]
```

* 히스토리

```
히스토리 = data['settings']['history'][견종이름]['akc_org_history']

히스토리 = data['settings']['breed']['history']['content']

히스토리에서 사용하는 슬라이드[{
    img_html,
    credit
}] = data['settings']['breed']['history']['slides']
```

* 사진

```
[{
    src,
    alt,
    caption
    credit
}] = data['settings']['breed']['media'][gallery]
```

```
표준사진 = data['settings']['breed']['standard'][image]
```

* 인기도

인기도는 작년부터 10개년 존재 
예를들어 현재 2025년도면 2024부터 2015까지 존재한

```
인기도 = data['settings']['breed_data']['basic'][popularity_연도]
```

### Needs to Keep
```
['setting']['breed_data']['basics']["THE DOG NAME"]['related_breeds_items']['temperament']

혈통 연관성 유사도 score 당 breed_group 에 특정 값으로 정도 강화 및 강도 약화 계산(정확도 높임)

['setting']['breed_data']['traits']["THE DOG NAME"]['traits']['각 모든 키 값']['score']
같은 위치 ['breed_group']
```