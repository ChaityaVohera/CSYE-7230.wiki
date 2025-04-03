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
               *  git clone https://github.com/ChaityaVohera/CSYE-7230.git
               *  cd CSYE-7230/backend

    	2.	Install Dependencies
                * npm install

	3.	Configure Environment Variables
                * Create a .env file in the backend/ directory:
                PORT=5000
                JWT_SECRET=your_secret_key
                DATABASE_URL=postgresql://<user>:<password>@<host>:<port>/<db_name>

	4.	Run the Server 
             *    npm run dev


## Frontend Setup

	1.	Navigate to the frontend directory:
             *    cd ../frontend

	2.	Install Dependencies
              *   npm install

	3.	Start the App
               *  npm run dev

	4.	Access the app at http://localhost:3000


## Testing Setup

	1.	Backend Testing (Jest + Supertest)
                Run:
               *  npm run test


	2.	Frontend Testing (optional setup)
                You can use tools like React Testing Library if added.

## AWS Deployment (Terraform + Docker)


	1.	Infrastructure Provisioning via Terraform
                From the infrastructure/ directory:
                terraform init
                terraform apply


	## Services Deployed
	•	EC2 Instances (Backend)
	•	RDS PostgreSQL
	•	S3 Bucket (optional for file storage)




## Docker Support

To run the full stack using Docker:
docker-compose up --build
Ensure your docker-compose.yml defines services for:
	•	frontend
	•	backend
	•	postgres