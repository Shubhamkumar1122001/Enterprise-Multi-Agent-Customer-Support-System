#requiremnt.txt
fastapi>=0.115,<1 
//create entire restAPI services as well as web apps
uvicorn[standard]>=0.30,<1
// server to launch the fastAPI
jinja2>=3.1,<4
//Dependency of fastAPI
python-dotenv>=1,<2
pydantic-settings>=2,<3
//Create config file
langgraph>=0.2,<2
//entire orchestration
langchain-aws>=0.2,<2
//To access amazon bedrock we are using this
langchain-core>=0.3,<2
//different kind of utility fncs we are using from langchain such as extract document ,chunking and all
pinecone>=5,<9
//pinecone vector database
nemoguardrails>=0.12,<1
//Security purpose
httpx>=0.27,<1
//Dependency packg
psycopg[binary,pool]>=3.2,<4
//Dependency packg
langgraph-checkpoint-postgres>=2,<4
// langgraph also have state memory.We also have to save checkpoints so we are using postgres
glassflow-rius>=1,<2
//obserbility tools



# Enterprise-Multi-Agent-Customer-Support-System

conda create -n project python=3.12 -y
conda activate project

pip install -r requirements.txt