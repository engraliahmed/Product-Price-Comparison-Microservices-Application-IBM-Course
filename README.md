# 💻 Product Price Comparison Microservices Application

This project is an integrated application built using multiple microservices, demonstrating deployment on **IBM Cloud Code Engine**. The application allows users to select a product, view a list of dealers offering that product, and compare the prices from those dealers.

---

## 🎯 Objectives Achieved

* Deployed multi-language backend microservices (**Python** and **Node.js**) on IBM Cloud Code Engine.
* Deployed a frontend microservice to consume the backend APIs.
* Successfully configured inter-service communication using **deployment URLs** to replace local host configurations.

---

## 🏛️ Application Architecture

The application consists of three main, independent microservices:

| Component | Technology | Port | Functionality |
| :--- | :--- | :--- | :--- |
| **Product Details (prodlist)** | Python | 5000 | Provides API endpoints to retrieve the list of available products and which dealers sell them. |
| **Dealer Pricing (dealerdetails)** | Node.js | 8080 | Provides API endpoints to retrieve specific pricing information for a product from a dealer, or from all dealers. |
| **Frontend (frontend)** | HTML/JavaScript/Axios | 5001 | The user interface that dynamically fetches products and dealer prices from the two backend services and displays the comparison. |

---

## 🛠️ Deployment Steps (IBM Code Engine CLI)

The entire application was deployed using the Code Engine CLI commands in a single IBM Cloud project.

### 1. Backend Deployment

**Product Details (Python):**

```bash
ibmcloud ce application create --name prodlist \
--image us.icr.io/${SN_ICR_NAMESPACE}/prodlist \
--registry-secret icr-secret \
--port 5000 \
--build-context-dir products_list \
--build-source [https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git](https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git)
# Save the deployment URL for configuration.

ibmcloud ce application create --name dealerdetails \
--image us.icr.io/${SN_ICR_NAMESPACE}/dealerdetails \
--registry-secret icr-secret \
--port 8080 \
--build-context-dir dealer_details \
--build-source [https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git](https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git)
# Save the deployment URL for configuration.

I would be happy to modify the project description for you!Based on your previous request, it seems you want the content to be formatted using Markdown so that it displays correctly and interactively when uploaded to GitHub.I will take the original content and ensure it is clean, structured Markdown, with interactive elements (like the $\text{Click for Answer}$ sections) clearly defined.Here is the modified Markdown file:Markdown# 💻 Product Price Comparison Microservices Application

This project is an integrated application built using multiple microservices, demonstrating deployment on **IBM Cloud Code Engine**. The application allows users to select a product, view a list of dealers offering that product, and compare the prices from those dealers.

---

## 🎯 Objectives Achieved

* Deployed multi-language backend microservices (**Python** and **Node.js**) on IBM Cloud Code Engine.
* Deployed a frontend microservice to consume the backend APIs.
* Successfully configured inter-service communication using **deployment URLs** to replace local host configurations.

---

## 🏛️ Application Architecture

The application consists of three main, independent microservices:

| Component | Technology | Port | Functionality |
| :--- | :--- | :--- | :--- |
| **Product Details (prodlist)** | Python | 5000 | Provides API endpoints to retrieve the list of available products and which dealers sell them. |
| **Dealer Pricing (dealerdetails)** | Node.js | 8080 | Provides API endpoints to retrieve specific pricing information for a product from a dealer, or from all dealers. |
| **Frontend (frontend)** | HTML/JavaScript/Axios | 5001 | The user interface that dynamically fetches products and dealer prices from the two backend services and displays the comparison. |

---

## 🛠️ Deployment Steps (IBM Code Engine CLI)

The entire application was deployed using the Code Engine CLI commands in a single IBM Cloud project.

### 1. Backend Deployment

**Product Details (Python):**

```bash
ibmcloud ce application create --name prodlist \
--image us.icr.io/${SN_ICR_NAMESPACE}/prodlist \
--registry-secret icr-secret \
--port 5000 \
--build-context-dir products_list \
--build-source [https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git](https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git)
# Save the deployment URL for configuration.

Dealer Pricing (Node.js):Bashibmcloud ce application create --name dealerdetails \
--image us.icr.io/${SN_ICR_NAMESPACE}/dealerdetails \
--registry-secret icr-secret \
--port 8080 \
--build-context-dir dealer_details \
--build-source [https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git](https://github.com/ibm-developer-skills-network/dealer_evaluation_backend.git)
# Save the deployment URL for configuration.

2. Frontend Configuration and DeploymentConfiguration Note: The frontend repository was cloned and the main index.html file was updated to use the live URLs from the two backend deployments for produrl and dealerurl before deployment.Frontend Deployment:Bashibmcloud ce application create --name frontend \
--image us.icr.io/${SN_ICR_NAMESPACE}/frontend \
--registry-secret icr-secret \
--port 5001 \
--build-source .
