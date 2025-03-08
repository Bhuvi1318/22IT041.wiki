Step 1:
run ml-model_file

command : python ml-model.py

![image](https://github.com/user-attachments/assets/3959d272-ddd8-4a90-8f9c-5fac1989474f)

Step 2: in Github go to actions and click setupworkflows and insert code and change the name(hello-world.yml)

code: 

name: hello-world-Sakthi
on: push
jobs:
  my-job:
    runs-on: ubuntu-latest
    steps:
      - name: Print your name
        run: echo "Hello World-Sakthi!"

ouput:

![image](https://github.com/user-attachments/assets/515a6b3e-9ead-4b4b-a54a-57f58b44e703)


step 3: create a new file .github/workflows -> add file 

file name -> docker-pipeline

![image](https://github.com/user-attachments/assets/1ec283f5-3f24-4636-97f5-d9012597deee)

output:

![image](https://github.com/user-attachments/assets/b2d6cf9b-5486-49b4-b0dc-b8fa4d86e3cf)


![image](https://github.com/user-attachments/assets/c933b6a0-e599-496a-9385-f8957d20a213)

after go to settings and then click secret and varibles:

add varible name in dockerhub username

add secret in dockerhub password

final ouput: 

![image](https://github.com/user-attachments/assets/bce61d9f-b2b9-4291-9a22-0df501172179)








