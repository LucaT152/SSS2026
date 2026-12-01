FROM python

WORKDIR /app

RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git .

WORKDIR /app/backend

RUN pip install -r requirements.txt

ENTRYPOINT ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
