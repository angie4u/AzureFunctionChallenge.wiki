### Azure Function VS Code에서 로컬 개발시 Cosmos DB Binding을 위한 별도의 Extension 설치 명령어 
```
func extensions install -p Microsoft.Azure.WebJobs.Extensions.CosmosDB -v 3.0.0-beta7
```
이전 버전은 설치하지 말자.. 에러로 암걸릴 수 있다. (그래 이게 내가 돈받는 이유야..)
뭔가 에러가 발생했다면 분노를 잠시 가다듬고..  아래의 링크를 참고해보자. 
* [https://github.com/Azure/azure-functions-host/issues/2598](https://github.com/Azure/azure-functions-host/issues/2598)

