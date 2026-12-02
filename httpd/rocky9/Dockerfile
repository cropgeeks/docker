FROM rockylinux:9

RUN yum -y --setopt=tsflags=nodocs update && \
    yum -y --setopt=tsflags=nodocs install \
		httpd \
		perl-CGI && \
	yum clean all

RUN echo "ServerTokens Prod" >> /etc/httpd/conf/httpd.conf
RUN echo "ServerSignature Off" >> /etc/httpd/conf/httpd.conf

EXPOSE 80 443

CMD ["/usr/sbin/httpd", "-DFOREGROUND"]
