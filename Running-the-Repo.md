### #  Running the REPO

* git clone https://github.com/ChaityaVohera/CSYE-7230.git
* cd CSYE-7230


### #  Copy the environment variables below and create a .env file in the backend/ directory:

PORT=5000
JWT_SECRET=your_jwt_secret
DATABASE_URL=postgresql://<username>:<password>@<host>:5432/<database>
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
SENDGRID_API_KEY=your_sendgrid_key
EMAIL_FROM=noreply@huskyconnect.app


### # Start the App Locally

In one terminal:
* cd backend
* npm install
* npm run dev