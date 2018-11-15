# What is Cosine similarity?

<br>

# Cosine Similarity

![Imgur](https://i.imgur.com/SLZVf4w.png)

- 두 벡터 사이의 각도를 측정함. 
- 각도를 통해 두 벡터가 얼마나 비슷한지 측정함 
- 단위의 영향을 받지 않음.  
> 단위의 영향을 받지 않기 때문에 text mining에 활용되기 좋다. 

<br>

![Imgur](https://i.imgur.com/VDmyiMg.png)

- `|A|cos(theta)`는 벡터a가 벡터b에 projection되는 것을 표현한다. 

![Imgur](https://i.imgur.com/c57qgmS.png)

- 만약 벡터A와 벡터B가 같은 방향을 향하고 있다면 `|A|cos(theta)`의 값이 커질 것이다. 
- 벡터A와 벡터B가 다른 방향을 향할 수록 `|A|cos(theta)`의 값은 작아질 것이고. 
- 벡터A와 벡터B가 직교한다면(완전히 다른 방향을 향하고 있다면), `|A|cos(theta)`는 0값을 가지게 된다. 
- 반대로 벡터A와 벡터B가 반대 방향을 향하고 있다면 `|A|cos(theta)`의 값은 음으로 커진다. 

<br>

# Euclidean Distance

![Imgur](https://i.imgur.com/SgCxpiv.png)


- 점들 사이의 거리를 구함. 
- 단위의 영향을 많이 받음. 
- 단위가 서로 다른 2개 벡터를 비교할 때 어려움이 있음. 

### 유클리디안 거리(*d*)와 코사인 유사도(theta)를 표현한 그림

![유클리디안 거리와 코사인 유사도의 관계를 보여준 그래프](https://i.imgur.com/RVGvrsJ.png) 

- **코사인 유사도**는 각도를 측정하고, 벡터의 길이는 고려하지 않는다. 

<br><br>

# Then Why Cosine Similarity?

- 단위나 출현 빈도수의 영향(=length of vector)을 받지 않으므로 단위가 다르거나, 출현빈도가 서로 다르나 데이터에 대한 유사도를 측정하고 싶을 때 사용하기 용이하다! 

<br><br><br>

*** 

<br>

# 참고자료

- 벡터공간을 이용해 코사인 유사도를 그래프로 쉽게 설명한 [포스팅](http://blog.christianperone.com/2013/09/machine-learning-cosine-similarity-for-vector-space-models-part-iii/)
- 유클리디안거리와 코사인 유사도를 비교하며 설명한 [포스팅](https://cmry.github.io/notes/euclidean-v-cosine)

