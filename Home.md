
# 기업연계형 파이널 프로젝트

### Description

```
 인공지능과 영상기술의 융합을 통해 영상 안에서 시간과 공간, 능력을 초월하는 아바타 제작 서비스를 제공하기 위해 모였습니다.
```

<br>

> 프로젝트 명 <br>
**JenaPark**

> 프로젝트 기간 <br>
`2022.09.06 - 2022.10.14`

> 프로젝트 팀원 👪

- **UIUX**
  - 김유찬, 김동관, 이승현
- **FE**
  - 김민구, 김수현, 김채욱, 신재일
- **BE**
  - 김윤겸([@yoongyum](https://github.com/yoongyum)), 이창희([@WindowH22](https://github.com/WindowH22)), 강소영([@soyoungkangme](https://github.com/soyoungkangme))

> URL
- Client : https://jennapark.netlify.app/
- API Server : https://api.fafago.link/

## Env

> ### FE - [Repo](https://github.com/FinalProject-AIPARK/JenaPark-FE)
`React`, `Redux`, `Vite`, `TypeScript` <br><br>


> ### BE
`Java11`, `Spring Data JPA`, `Spring Security`, `JWT`, `Redis`, `MySQL`, `Swagger`, `OAuth2` <br>

`Python3`, `gTTS`, `boto3`, `moviepy`, `scipy`, `numpy`

#### OpenAPI
`Google Login`, `Kakao Login`

#### Server
`EC2`, `S3 Bucket`, `AWS Certification Manager`, `CloudFront`, `ELB(Application Load Balancer)`, `RDS`, `Route53`

#### CI/CD
`Jenkins`, `Docker`

> ### ETC
`git`, `Discord`, `Slack`, `Post Man`, `Docker DeskTop`

## Devops

![image](https://user-images.githubusercontent.com/72365815/195251298-5ae27df9-fb05-4717-9539-fe9dcbb403c3.png)

두개의 EC2를 사용, 하나는 CICD용 젠킨스 서버, 다른 하나는 API Server 

Redis 컨테이너는 RefreshToken을 저장하는 용도로 사용, 또한 로그아웃시 해당 AccessToken을 블랙리스트로 추가해서 접근을 제어

파이썬 컨테이너를 따로 생성하지 않고, Spring 서버에서 파이썬 스크립트를 사용하여 음성파일과, 영상파일을 생성한뒤 S3에 저장하도록 구현

![alb2](https://user-images.githubusercontent.com/72365815/195304987-6f399abd-ed8d-4556-b7cb-f89893587f16.png)

![s33](https://user-images.githubusercontent.com/72365815/195304591-16e3dea7-7ffa-4e9b-a527-6233537a10c9.png)


## DB Diagram
![image](https://user-images.githubusercontent.com/72365815/195251816-4f673977-1e3a-4ecc-b0b5-da4040172b80.png)

## Communication

Discord를 주로 사용하여 UIUX/FE/BE 팀원들과 실시간으로 소통을 원활하게 이루었습니다.
![discord](https://user-images.githubusercontent.com/72365815/195279364-c76403a8-cbb9-48df-9952-8377b68aba41.png)


## Role

이창희 (전체 팀장)

김윤겸 (BE 팀장)

강소영

<br>

## API 명세서

## Result
