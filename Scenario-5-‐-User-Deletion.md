<img src="https://github.com/user-attachments/assets/8292385f-61fb-449a-a1a3-f6ff16ddf7c1" width="500" height="500" />

## **Scenario Title**  
- User Deletion

## **User Profile**  
- Emma is a 35-year-old graphic designer from Berlin who has been using the platform to track her meals. However, she has decided to stop using the service due to personal reasons and wants to delete her account.

## **Use Case**  
- Emma needs to delete her account from the platform to ensure her personal information and data are removed.

## **Precondition**  
- Emma is already registered and logged into the platform.  
- Emma has access to her account settings.

## **Flow of Events**  
1. Emma logs into the platform and navigates to the account settings.  
2. She selects the "Delete Account" option from the settings menu.  
3. The system prompts her to confirm the account deletion.  
4. Emma reads the warning message about the irreversible consequences of deleting her account and clicks “Confirm Deletion.”  
5. The system asks her to enter her password to verify the request.  
6. Emma enters her password and clicks “Confirm.”  
7. The system processes the deletion request, removes her account.

## **System Response**  
- **Successful Deletion**: The system displays a confirmation message like “Your account has been successfully deleted. We're sorry to see you go, Emma.”  
- **Failed Deletion**: If there is an issue (e.g., incorrect password or system error), the system displays an error message prompting Emma to retry or contact support.

## **Requirements Covered**
## **Requirements Covered**

- **1.1.2: Profile Management**  
  - **1.1.2.1.10** Users shall be able to permanently delete their account through account settings.  
  - **1.1.2.1.11** Users shall see a confirmation step before permanently deleting their account to prevent accidental deletion.  
  - **1.1.2.1.12** Users shall be required to enter their password to verify their identity before account deletion.  
  - **1.1.2.1.13** The system shall display a warning message about the irreversible consequences of deleting the account.  
  - **1.1.2.1.14** The system shall process the account deletion and remove all personal data upon successful deletion.  
  - **1.1.2.1.15** The system shall display a confirmation message once the account is successfully deleted.  
  - **1.1.2.1.16** If the account deletion fails, the system shall display an error message and provide an option to retry or contact support.  

- **1.1.3: User Types and Permissions**  
  - **1.1.3.2.1.8** Registered users shall have the option to delete their account via their profile settings.  

- **2.2: Security and Privacy**  
  - **2.2.5** The system shall securely remove all personal information from the platform’s database upon account deletion to ensure user privacy.  
  - **2.2.6** The system shall ensure that any shared content (such as recipes or meal plans) is deleted as part of the account deletion process.  

## **Mockups**  
![User deletion](https://github.com/user-attachments/assets/4ec7b93a-01b4-4fee-b2f5-cb77ba6f0928)

