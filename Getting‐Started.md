#### 1. [Flutter Environment Setup](https://flutter.dev/docs/get-started/install)

> **Note**: Flutter sdk version `3.16.5` is recommended to run project

#### 2. Clone the repo

```sh
$ git clone https://github.com/aditya263/skribbl.git
$ cd skribbl/
```

#### 3. Create your account on Mongodb
1. Log in to your MongoDB Atlas account at 
[https://cloud.mongodb.com](https://account.mongodb.com/account/login).
2. Click on `Create cluster`.
* After signing in, you will be directed to the MongoDB Atlas dashboard. Here, click on the “Create” button to begin creating your MongoDB cluster.

![image](https://github.com/user-attachments/assets/6cf0cf76-b6b7-4bb3-a363-015bdef9bc83)

3. Choose Cluster Configuration.
* In the cluster configuration section, you can choose the options that suit your needs. For simplicity and cost-effectiveness, we recommend choosing the `Free` tier. Additionally, select AWS as the cloud provider.

![image](https://github.com/user-attachments/assets/b4cdb1e4-4203-4155-853d-69a587b53b30)

4. Set Username and Password
* Next, you’ll need to set a username and password for your MongoDB cluster. Ensure that you choose a strong password for security.

![image](https://github.com/user-attachments/assets/8e069fa3-1813-4366-b236-e64972f0eed9)

5. Configure IP Whitelist
* To connect to your MongoDB cluster from your server, you need to specify the IP address from which connections will be accepted. Click on the “Add IP Address” button and enter the IP address of your server.

![image](https://github.com/user-attachments/assets/a3a1c510-75fe-48b2-a345-6e473a87fa6a)

6. Create the Cluster
* With all the configuration settings in place, click on the “Finish and Close” button to initiate the cluster creation process. MongoDB Atlas will set up your cluster based on your chosen configuration.

![image](https://github.com/user-attachments/assets/76326645-b9da-4a37-a9f4-a8a8481c80c8)

7. Connect to Your Cluster
* Once the cluster is created and running, you can obtain the connection string from the MongoDB Atlas dashboard. This connection string can be used in your application to connect to the MongoDB cluster.

```sh
mongodb+srv://<Mongodb_Username>:<Mongodb_Password>@skribblclone.v7n7th6.mongodb.net/?retryWrites=true&w=majority
```

Replace Mongodb username and password with your credential in the command.

or you can also replace
```sh
mongodb+srv://<Mongodb_Username>:<Mongodb_Password>@skribblclone.v7n7th6.mongodb.net/?retryWrites=true&w=majority&appName=SkribblClone
```
inside `server > index.js` file.

#### 4. Steps to run App.

1. Find your IP address
* **Note**: Please replace your IP address inside connect function inside `lib > paint_screen.dart` file.
2. Start the server.
```sh
cd server
npm run dev
```
3. Run Project in Chrome
```sh
flutter run -d chrome 
```


