### Azure Function VS Code에서 로컬 개발시 Cosmos DB Binding을 위한 별도의 Extension 설치 명령어 
```
func extensions install -p Microsoft.Azure.WebJobs.Extensions.CosmosDB -v 3.0.0-beta7
```
이전 버전은 설치하지 말자.. 에러로 암걸릴 수 있다. (그래 이게 내가 돈받는 이유야..)
뭔가 에러가 발생했다면 분노를 잠시 가다듬고..  아래의 링크를 참고해보자. 
* [https://github.com/Azure/azure-functions-host/issues/2598](https://github.com/Azure/azure-functions-host/issues/2598)

### Azure Function 500 Error 
로컬에서 디버깅 및 테스트 했을때에는 잘만 동작하다가 Azure에 배포하면 아래와 같은 에러를 만날 수도(?) 있다
```
Exception while executing function: Functions.GetRating. mscorlib: One or more errors occurred. D:\home\site\wwwroot\GetRating\index.js:6
module.exports = async function (context, req) {
                       ^^^^^^^^
```
찾아보니 Azure Function의 런타임이 최신것이 아니거나, Node Version 문제 때문일 수 있다. 
현재 Node Version은 8.9.4 이지만, Azure Function의 런타임이 버전 1 이므로 이 버전을 업데이트 해주어야 할 것 같다. 
* [https://github.com/Azure/azure-functions-host/issues/2578](https://github.com/Azure/azure-functions-host/issues/2578)

현재 설치된 Azure Functions의 런타임을 알고 싶다면 cli에서 func라고 입력하면 된다. 

Function runtime을 바꾸는 가장 쉬운 방법은 Application Settings에서 아래의 값을 다음과 같이 바꾸어주는 것이다. 
```
FUNCTIONS_EXTENSION_VERSION = beta
```
