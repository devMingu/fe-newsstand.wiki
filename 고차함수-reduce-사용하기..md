자바스크립트에서 배열은 유용한 고차함수들을 제공한다.
- forEach
- map
- filter
- reduce

솔직히 reduce는 언제 사용하는지 잘 모르겠어서 윤규님이 적용하시는 부분에 비슷하게 적용해볼려고 노력했다.

**[reduce 사용 전]**

``` javascript
newsTitles.map((it, idx) => {
    if (idx !== 0) {
      const li = `<li> ${it} </li>`;
      newsListParent.innerHTML += li;
    }
  });
```

**[reduce 사용]**

``` javascript
newsListParent.innerHTML = newsTitles.reduce((acc, element) => {
    return acc + `<li> ${element} </li>`;
  }, "");
```

reduce는 무언가를 누적할때 많이 사용하는것 같은데, innerHtml로 태그를 추가해줄때 유용하게 사용할 수 있고 
reduce를 사용하면서 다른 개발자들이 봤을때 어느정도 유추가 가능해서 좋은 것 같다.
