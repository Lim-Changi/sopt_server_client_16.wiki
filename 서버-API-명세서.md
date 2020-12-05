54.180.189.240:4040/

노래 목록 API

| 메소드 | 경로                  | 설명             |Query      |
| ------ | --------------------- | ---------------- |----------------|
| GET    | /songs?rank= | 노래목록 |rank|


<br/><br/>
## Query (입력 예시)
``` 
?rank=most //지금 가장 많이 검색한
?rank=twentys //20대 인기 순위
?rank=foreign //해외 인기 순위
?rank=now //지금 가장 많이 듣는

```
## Response

### ⭕️ Success 200


``` json
//?rank=most
{
    "success": 200,
    "songs": [
        {
            "id": 1,
            "title": "VVS (Feat. JUSTHIS) (Prod. Gro",
            "subtitle": "미란이, 먼치맨, Khundi Panda, 머쉬베놈 (",
            "songimageUri": "https://cdnimg.melon.co.kr/cm2/album/images/105/21/601/10521601_20201120125511_500.jpg/melon/resize/120/quality/80/optimize",
            "most": 2000
        },
        {
            "id": 2,
            "title": "Dynamite  ",
            "subtitle": "BTS",
            "songimageUri": "https://cdnimg.melon.co.kr/cm2/album/images/104/79/150/10479150_20200918102847_500.jpg/melon/resize/120/quality/80/optimize",
            "most": 1900
        },
]
        
}

//?rank=twentys
{
    "success": 200,
    "songs": [
        {
            "id": 1,
            "title": "VVS (Feat. JUSTHIS) (Prod. Gro",
            "subtitle": "미란이, 먼치맨, Khundi Panda, 머쉬베놈 (",
            "songimageUri": "https://cdnimg.melon.co.kr/cm2/album/images/105/21/601/10521601_20201120125511_500.jpg/melon/resize/120/quality/80/optimize",
            "twentys": 200
        },
        {
            "id": 20,
            "title": "뻔한남자",
            "subtitle": "이승기",
            "songimageUri": "https://cdnimg.melon.co.kr/cm2/album/images/105/18/190/10518190_20201113143007_500.jpg/melon/resize/120/quality/80/optimize",
            "twentys": 104
        }
]
        
}



```


### ❌ Fail 500


```json
{
    '서버 에러 입니다'
}
```

<br/><br/>

