## Prerequisites

Before you begin, ensure you have the following installed:
	•	Node.js (v18+)
	•	Docker & Docker Compose
	•	PostgreSQL (local or cloud)
	•	Terraform CLI
	•	AWS CLI (configured)
	•	Git

## Backend Setup

	1.	Clone the Repository
                git clone https://github.com/ChaityaVohera/CSYE-7230.git
                cd CSYE-7230/backend

    	2.	Install Dependencies
                npm install

	3.	Configure Environment Variables
                Create a .env file in the backend/ directory:
                PORT=5000
                JWT_SECRET=your_secret_key
                DATABASE_URL=postgresql://<user>:<password>@<host>:<port>/<db_name>

	4.	Run the Server 
                npm run dev

