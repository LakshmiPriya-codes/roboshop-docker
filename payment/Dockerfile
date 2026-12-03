FROM python:3.9
WORKDIR /app
COPY requrimets.txt .
COPY payment.ini .
COPY *.py .
RUN pip3 install -r requirements.txt
CMD ["uwsgi", "--ini", "payment.ini"]