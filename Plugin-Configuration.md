## Plugin Configuration

### 1. **Access Plugin Settings**

- Go to Extensions > My Extensions.
- Locate Cybersource Payment and click configure to open the plugin settings.

### 2. **General Settings**

#### **Sales Channel**
- Select the sales channel(s) where you want Cybersource to be active.

![Screenshot from 2025-04-18 14-06-54](https://github.com/user-attachments/assets/05e7a361-3444-4d8a-a6e1-024317beb39d)


#### **Environment**
- You can switch to Production environment or not .

![Screenshot from 2025-04-18 14-07-17](https://github.com/user-attachments/assets/5160c2c0-2781-46df-aa6c-987d9d7e0b5a)

#### **Live Account Keys**
- Enter the organization ID , access KEY and the share product Key

![Screenshot from 2025-04-18 14-07-46](https://github.com/user-attachments/assets/a54c889e-2091-49e6-b630-63d31ca973fa)

#### **Sanbox Account Keys**
- Enter the organization ID , access KEY and the share product Key for the sandbox account keys.

![Screenshot from 2025-04-18 14-58-37](https://github.com/user-attachments/assets/164631e8-8e6b-4ec2-ab22-dc60199560a9)

#### **Transaction Type**
- Choose between Auth Only or Auth & Capture.

![Screenshot from 2025-04-18 14-08-39](https://github.com/user-attachments/assets/89e82fa6-9e4a-4f08-bf9e-e4c5157de9be)

![Screenshot from 2025-04-18 14-08-56](https://github.com/user-attachments/assets/fee51fe6-fa31-4dff-b19c-effb5c9665cd)

#### **3D Secure**
- You can enable 3ds.

![Screenshot from 2025-04-18 14-09-13](https://github.com/user-attachments/assets/4a6a447d-5215-4011-86eb-c58ec32de8df)

### 3. **Save Configuration**

- Click Save in the top-right corner to store your settings.

## Webhook Usages
- Webhooks will install automatically when you active the plugin.
- Also you can manage webhooks using the command line interface (CLI) commands provided by the plugin. These commands allow you to create, read, update, and delete webhooks as needed. 
```
bin/console cybersource:create-webhook
```

```
bin/console cybersource:read-webhook
```

```
bin/console cybersource:update-status-webhook --active=true
```

```
bin/console cybersource:delete-webhook
```