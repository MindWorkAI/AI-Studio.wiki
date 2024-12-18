The Confidence Level feature in AI Studio is designed to help you use only those Large Language Models (LLMs) that meet your privacy requirements for your specific use case.

For instance, if your work involves processing highly sensitive data, you can configure the confidence scheme to trust only self-hosted models. This ensures that sensitive information remains restricted to local environments.

_**Note:**_ The confidence levels used here are for demonstration purposes only and should not be used as guidelines for individual confidence levels.

**Customizable Confidence Schemes**

_Pre-installed Levels:_ AI Studio includes predefined confidence levels based on the country of origin, helping you evaluate the trustworthiness of models at a glance (e.g., self-hosted, US-based, or EU-based models).

_Custom Configurations:_ You can create individual confidence schemes tailored to your preferences, categorizing models based on their provider (e.g., self-hosted, OpenAI, Anthropic, etc.).

**Default Settings**

By default, AI Studio does not enforce a minimum confidence level, shows the different confidence levels, and and trusts providers from both the US and Europe app-wide.

Follow these steps to adjust the default confidence settings in AI Studio:

**1. Go to Settings**

<img src="https://github.com/user-attachments/assets/21b7bbd6-697c-4234-9a85-5109358e45c4" alt="Settings" width="600">

**2. Select Configure Providers**

<img src="https://github.com/user-attachments/assets/3c6780c4-fab2-4975-952f-d7afa86b6409" alt="Configure_Providers" width="600">

**3. Enforcing a Minimum Confidence Level**

You can enable the option to enforce a minimum confidence level across the app if needed. When this feature is enabled, only models meeting or exceeding the specified minimum confidence level will be available for use in chats or assistants, ensuring that all interactions align with your privacy and trust requirements.

<img src="https://github.com/user-attachments/assets/b316e9db-d646-4507-8299-c2bd5e6114ef" alt="enforce_confidence" width="600">

**4. Select a Confidence Scheme**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**4.1. Use Pre-installed Levels**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. Open the `Select a confidence scheme` drop-down menu.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Choose one of the pre-installed schemes from the list.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/user-attachments/assets/33c726cd-91d8-4c6d-8237-8889174679ca" alt="pre-installed_schemes" width="600">

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**4.2. Create a Custom Configuration**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. Open the `Select a confidence scheme` drop-down menu.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Click `Configure your own confidence scheme`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c. Customize the `Confidence Level` for each LLM Provider by selecting an option from their respective drop-down menus. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_**Important:**_ Once you set the `Confidence Level` for a provider, you must select one of the levels. It is not possible to revert to `Not Yet Configured`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/user-attachments/assets/3b642a97-7d25-4627-9136-36dec3358da9" alt="custom_schemes" width="600">

**5. Viewing the Confidence Card**
Once different confidence levels have been configured, you can review a `Confidence Card` for each model directly within chats or assistants. The `Confidence Card` provides an overview of the model’s assigned confidence level, helping you quickly verify its compliance with your trust and privacy requirements.

<img src="https://github.com/user-attachments/assets/c352e6eb-06f9-4626-bf86-3067740dcf61" alt="confidence_card" width="600">

<img src="https://github.com/user-attachments/assets/10d4b348-6444-438a-8a64-d59254f51c94" alt="confidence_card_assistant" width="600">