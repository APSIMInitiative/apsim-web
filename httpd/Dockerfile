# Dockerfile for building httpd docker image for apsim web services.
FROM httpd:2.4.71

# Copy in vrtual host config files from the hosts directory.
COPY ./hosts/*.conf /usr/local/apache2/conf/extra/httpd-vhosts.conf.d/

# Copy certificates.
COPY .certs/24e37b8baec6b898.crt /usr/local/apache2/conf/24e37b8baec6b898.crt
COPY .certs/conf/24e37b8baec6b898.pem /usr/local/apache2/conf/24e37b8baec6b898.pem
COPY .certs/gd_bundle_dv-r1-g2.crt.pem /usr/local/apache2/conf/gd_bundle_dv-r1-g2.crt.pem

# Copy in config file overrides.
COPY httpd.conf /usr/local/apache2/conf/httpd.conf
COPY httpd-ssl.conf /usr/local/apache2/conf/extra/httpd-ssl.conf
