FROM python:3.11-slim

# 1. Install system tools + ALL Perl modules Nikto needs
RUN apt-get update && apt-get install -y --no-install-recommends \
    nmap \
    perl \
    libjson-perl \
    libnet-ssleay-perl \
    libxml-writer-perl \
    libwhisker2-perl \
    git \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# 2. Install Nikto
RUN git clone --depth 1 https://github.com/sullo/nikto.git /opt/nikto && \
    ln -s /opt/nikto/program/nikto.pl /usr/local/bin/nikto

WORKDIR /app

# 3. THE FIX: Silencing "Not Defined" warnings and increasing limits
# This writes the missing variables directly into Nikto's config file
RUN echo "CHECKMETHODS=HEAD" >> /opt/nikto/program/nikto.conf && \
    echo "RFIURL=http://localhost/rfi.txt" >> /opt/nikto/program/nikto.conf && \
    echo "FAILURES=100" >> /opt/nikto/program/nikto.conf && \
    echo "@@DEFAULT=@@ALL" >> /opt/nikto/program/nikto.conf

# 4. Safe install of requirements
COPY requirements.txt .
RUN pip install --no-cache-dir flask flask-cors && \
    pip install --no-cache-dir -r requirements.txt || true

COPY . .
EXPOSE 5000

# 5. Run Flask
CMD ["flask", "run", "--host=0.0.0.0", "--port=5000"]