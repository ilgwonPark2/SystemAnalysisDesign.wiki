## Use AWS free tier

### 1. Sign up the AWS 
[AWS Korea Link](https://aws.amazon.com/ko/free)

[Helping Sing up (Explanation)](https://www.cryptocoin.kr/entry/AWS-%EC%95%84%EB%A7%88%EC%A1%B4%EC%9B%B9%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%94%84%EB%A6%AC%ED%8B%B0%EC%96%B4-%EC%9C%88%EB%8F%84%EC%9A%B0-%EB%AC%B4%EB%A3%8C%EA%B0%80%EC%83%81%EC%84%9C%EB%B2%84-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

To use the AWS Free tier, sign up the AWS firstly

### 2. Create VM
After sign up, login the AWS and make VM like below.
![image](https://t1.daumcdn.net/cfile/tistory/991F2B3D5A75BFB903)

Then, I select the Amazon Machine Image with free tier available
![image](https://user-images.githubusercontent.com/35253077/46957930-9d44aa80-d0d3-11e8-938b-9bdfe7ded19a.png)

Then, choose the instance type (only 1 cpu and 1gb RAM with free tier. I think this is very little for us)
![image](https://github.com/ilgwonPark2/SystemAnalysisDesign/projectshttps://user-images.githubusercontent.com/35253077/46958195-35429400-d0d4-11e8-9783-6ff7d2c58513.png)

Then, create key pair file(.perm)
![image](https://user-images.githubusercontent.com/35253077/46958320-88b4e200-d0d4-11e8-9e0b-fbfc0bcb0b05.png)

Then, click the Yes button. Then, the VM will be created!
![image](https://user-images.githubusercontent.com/35253077/46958510-f06b2d00-d0d4-11e8-96b4-7e70045ae937.png)

### 3. SSH connection by putty software
Download the puttygen.exe and puttyconnect via below link
[putty download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
![image](https://user-images.githubusercontent.com/35253077/46958776-8e5ef780-d0d5-11e8-977f-6a2621e6bdbc.png)

By using puttygen, translate the perm file into ppk file(private key)
![image](https://user-images.githubusercontent.com/35253077/46959071-29f06800-d0d6-11e8-8045-385d4afcabc5.png)

Then, by using putty(connector) carry out SSH connection
![image](https://user-images.githubusercontent.com/35253077/46959544-47720180-d0d7-11e8-9633-b1df3f81df70.png)

![image](https://user-images.githubusercontent.com/35253077/46959285-a71bdd00-d0d6-11e8-9fda-51151a667d04.png)




