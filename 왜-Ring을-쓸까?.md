Ring을 써서 웹 애플리케이션을 만들면 아래와 같은 장점이 있다.

* 클로저 함수와 맵으로 애플리케이션을 만들 수 있다.
* 자동으로 다시 로드되는 개발 서버에서 애플리케이션을 실행할 수 있다.
* 애플리케이션을 자바 서블릿으로 컴파일할 수 있다.
* 애플리케이션을 자바 war 파일로 패키징할 수 있다.
* 이미 있는 다양한 미들웨어를 가져다 쓸 수 있다.
* 애플리케이션을 [Amazon Elastic Beanstalk][1]나 [Heroku][2] 같은 클라우드 환경에 배포할 수 있다.

Ring은 클로저에서 웹 애플리케이션을 개발하는 데에 사실상 표준으로 쓰인다. 더 상위 수준(high level)의 프레임워크인 [Compojure][3]
나 [lib-noir][4]도 Ring을 그 기초로 쓴다.

Ring은 저수준(low-level) 인터페이스만을 제공하고, 만약 당신이 더 높은 수준의 인터페이스를 쓰기로 생각했을지라도, Ring이 어떻게 동작하는지 이해하는 것은 도움이 된다. Ring의 기본적인 이해 없이는 미들웨어를 작성할 수 없고, 당신의 애플리케이션을 디버깅하기도 더 어려울 것이다.

[1]: http://aws.amazon.com/elasticbeanstalk/
[2]: http://heroku.com
[3]: http://compojure.org
[4]: https://github.com/noir-clojure/lib-noir
[5]: http://www.webnoir.org/
