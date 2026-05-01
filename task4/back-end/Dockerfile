# Əsas imaj olaraq yenə Ubuntu istifadə edirik
FROM ubuntu:latest

# Yeniləmələri və lazımi proqramları (python3, pip3) yükləyirik
RUN apt-get update && apt-get upgrade -y
RUN apt-get install -y python3 python3-pip

# Mümkün "Externally Managed" xətasının qarşısını almaq üçün bu sətri əlavə edirik
RUN rm -f /usr/lib/python*/EXTERNALLY-MANAGED || true

# Flask-ı pip3 vasitəsilə yükləyirik
RUN pip3 install flask
RUN pip3 install flask flask-cors

# İşçi qovluğunu (Working directory) /app olaraq təyin edirik
WORKDIR /app

# Öz api.py faylımızı Docker-in içinə kopyalayırıq
COPY ./api.py /app/api.py

# Konteyner işə düşəndə bu əmr icra olunacaq
CMD ["python3", "api.py"]
