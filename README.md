<p align="center">
  <img src="https://img.shields.io/badge/Platform-Meta%20Ads-%230085FF?style=for-the-badge&logo=meta" alt="Platform Meta Ads">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Project Status">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License MIT">
</p>

🚀 Getting Started
Follow these instructions to get the project set up and running on your local machine.

1. Authentication with Meta Marketing API
This tool requires a System User Access Token for server-to-server API calls. To generate one:

Create a Meta Business App: Go to the(https://developers.facebook.com/) portal, create a new app of type "Business," and link it to your Business Manager account.

Create a System User: In your(https://business.facebook.com/settings), navigate to Users > System Users and add a new system user with an "Admin" role.

Assign Assets: Assign your new app and the target Ad Account as assets to the system user, granting "Full Control."

Generate Token: Generate a new token for the system user, selecting the app you created and granting the ads_management and business_management permissions.

Store Securely: Copy the generated token. You will use this in the configuration step.

2. Installation
Clone the repository and install the required Python dependencies.bash

Clone the repository
git clone https://github.com/your-username/paid-traffic-autopilot.git

Navigate to the project directory
cd paid-traffic-autopilot

Install the required dependencies
pip install -r requirements.txt


### 3. Configuration

Before running the script, you need to configure your credentials and account details.

1.  Rename the `config.example.yaml` file to `config.yaml`.
2.  Open `config.yaml` and fill in your details:

```yaml
# config.yaml
meta_api:
  access_token: 'YOUR_SYSTEM_USER_ACCESS_TOKEN'
  ad_account_id: 'act_YOUR_AD_ACCOUNT_ID'
4. Usage
Campaigns are defined in separate YAML files within the campaign_configs/ directory. An example example_campaign.yaml is provided.

To create a new campaign, run the main script from your terminal:

Bash

python main.py --action create_campaign --config campaign_configs/example_campaign.yaml
Upon successful execution, the script will log the IDs of the newly created campaign, ad sets, and ads.

📊 Results & Impact Showcase
This toolkit provides tangible improvements to the advertising workflow.

Efficiency Gains
A comparative analysis shows a dramatic reduction in the time required to deploy a moderately complex A/B test (e.g., 2 audiences x 5 creatives = 10 ad sets).

Sample Output
A successful run produces clear, actionable output confirming the campaign launch.

Snippet de código

[INFO] Initializing Meta Ads API client...
[INFO] Reading campaign configuration from: campaign_configs/example_campaign.yaml
[INFO] Creating campaign: 'Q4 Promo - Brand Awareness'...
 Campaign created with ID: 23851234567890
[INFO] Creating Ad Set 1: 'US - 25-45 - Interests'...
 Ad Set created with ID: 23851234567891
[INFO] Creating Ad 1 for Ad Set 1...
 Ad created with ID: 23851234567892
[INFO] Campaign deployment complete.
🛣️ Future Roadmap
This project provides a solid foundation for a more comprehensive marketing science toolkit. Future enhancements could include:

Automated Dashboards: Integration with Plotly or Seaborn to automatically generate performance dashboards from campaign results.

Advanced Experimentation: Adding support for more complex experimental designs, such as factorial or multi-cell lift studies.

MMM Data Pipeline: Building functionality to programmatically extract the necessary data for Marketing Mix Modelling inputs.

🤝 Contributing
Contributions are welcome! This project is intended as a portfolio piece, but improvements that align with the marketing science focus are encouraged. Please see the CONTRIBUTING.md file for guidelines on code style, pull requests, and issue reporting.

📜 License
This project is licensed under the MIT License - see the(LICENSE) file for details.

🙏 Acknowledgments
The official(https://github.com/facebook/facebook-python-business-sdk) for providing the core interface.

The broader data science and open-source communities for continuous inspiration.

