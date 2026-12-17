FROM python:3.11-slim

RUN apt-get update && apt-get install -y --no-install-recommends git && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git .

WORKDIR /app/backend
RUN sed -i 's|jwks = PyJWKClient(f"{issuer}/protocol/openid-connect/certs")|jwks = PyJWKClient("http://keycloak:8080/realms/banking/protocol/openid-connect/certs")|' auth.py
RUN pip install --no-cache-dir -r requirements.txt "fastapi[standard]"

EXPOSE 8000
CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]