## 문제 상황: 커져 가는 환경 변수 관리 포인트

MSA 환경에서 서비스가 증가함에 따라 각 서비스에서 관리해야 할 환경 변수가 많아졌습니다. 특히 Github Actions CI/CD 워크플로우에서 사용하기 위해 Secrets에서 환경 변수를 수동으로 업데이트하는 번거로움이 있었습니다.

## 해결 방안: Private Repository를 통한 환경 변수 관리

![image](https://github.com/user-attachments/assets/f56b8562-f64a-4785-b144-83351a42b3c8)

**Private repository**를 통해 환경 변수를 중앙에서 관리하여 민감한 정보를 외부에 노출시키지 않고, **GitHub Actions**와 연동해 배포 시 최신 환경 변수를 자동으로 반영할 수 있게 했습니다. 이를 통해 환경 변수 관리가 효율화되었습니다

특히, **GitHub Actions**와 연동하여 배포 시점에 최신 환경 변수를 쉽게 적용할 수 있도록 설정하였습니다. 아래는 저희 프로젝트의 CD 워크플로우의 일부입니다:

```yaml
 - name: Download .env file from private repo
        uses: actions/checkout@v4
        with:
          repository: pickple-ecommerce/config-secrets
          token: ${{ secrets.ACCESS_TOKEN }}
          path: temp-config-secrets

  - name: Move .env file to docker folder
    run: |
      cp temp-config-secrets/.env docker/.env

  - name: Copy .env file to EC2
    uses: appleboy/scp-action@v0.1.7
    with:
      host: ${{ secrets.AWS_EUREKA_GATEWAY_HOST }}
      username: ec2-user
      key: ${{ secrets.EC2_KEY }}
      source: "./docker/.env"
      target: "/home/ec2-user"
```

### 워크플로우 흐름

1. **Private Repository에서 .env 파일 다운로드**
2. **Docker 폴더로 .env 파일 이동**
3. **.env 파일을 EC2로 전송**

이러한 과정을 통해 CD 워크플로우가 배포 시 최신 환경 변수를 자동으로 반영하도록 할 수 있었습니다.

이 솔루션으로 **보안**, **관리 효율성**, **자동화**를 모두 달성했습니다.