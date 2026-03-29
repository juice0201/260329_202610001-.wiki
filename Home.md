1@ 포켓몬 타입 분류 AI



불타입

<img width="2652" height="1556" alt="image" src="https://github.com/user-attachments/assets/6d5626b8-7ca6-4895-ab36-e63e58aac0b8" />



불타입 정확도: 51%



물타입


<img width="2819" height="1532" alt="image" src="https://github.com/user-attachments/assets/97b60c99-fe22-4231-98a2-907be7de9a87" />



물타입 정확도: 96%




풀타입


<img width="2709" height="1501" alt="image" src="https://github.com/user-attachments/assets/2c215f08-a3e4-42b6-b11f-33dbf7e99f66" />




풀타입 정확도: 99%




물,풀 타입만 정확도가 높게 나온 이유: AI는  포켓몬 이미지에 어떤 색상과 특징이 있는지 공통점을 각 타입마다 살펴보고 판단을 하기 때문에 불 타입 샘플에 다양한 색을 가진 불타입 포켓몬을 넣은 불타입 분류는 정확도가 낮게 나왔고,  샘플에 거의 공통된 특징과 색을 가진 포켓몬 사진을 넣은 풀,물타입에서는 정확도가 높게 나왔다.

2@과일 ai 분류

귤사진을 넣고 테스트


<img width="2875" height="1552" alt="image" src="https://github.com/user-attachments/assets/80fb5d6d-ef08-4026-bd33-f489c48fc1d2" />




레몬 사진을 넣고 테스트
<img width="2761" height="1521" alt="image" src="https://github.com/user-attachments/assets/f75c94b6-5a71-4158-838c-c97041d69c6e" />

AI가 귤을 오렌지로 보고 레몬을 바나나로 볼 거란 예상과는 다르게 귤을 바나나로, 레몬을 오렌지로 보았다. 이는 바나나 샘플 사진의 배경색깔이 주황,노랑색인 사진이 있기 떄문에 이 사진으로 학습을 하여 AI가 귤을 바나나로 확인한 것이다.








<img width="2852" height="1552" alt="image" src="https://github.com/user-attachments/assets/765dd5a0-c8db-4b85-929a-85c03c4747a6" />





<img width="2726" height="1520" alt="image" src="https://github.com/user-attachments/assets/979ccad3-ba37-40ae-b3f2-c90391c4dc04" />


바나나 배경색깔이 하얀색인 것 뿐인 사진으로 바꿔봤더니 레몬사진을 바나나로 인식하기 시작했다.


Q1. 이 AI가 지도학습인 이유:비슷한 이미지를 반복해서 학습 시켰기 때문이다.
Q2.포켓몬AI가 과일AI보다 정확한 이유: 포켓몬 ai에는 배경화면이 하얀색인 사진만 넣은 반면, 과일 ai는 배경화면이 다양한 사진을 넣다보니 AI가 착각을 해 정확도가 낮게 나왔다.
Q3. 과일 분류 AI를 실제 마트에서 만들려면?:여러가지 카테고리의 사진들의 배경화면이 하얀색인 사진으로 최대한 많고 다양하게 학습을 시켜서 만들어야 할 것 같다. 








