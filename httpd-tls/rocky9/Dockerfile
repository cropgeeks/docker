FROM rockylinux:8

RUN yum -y --setopt=tsflags=nodocs update && \
	yum -y --setopt=tsflags=nodocs install \
		httpd \
		mod_ldap \
		mod_ssl && \
	yum clean all

RUN echo "ServerTokens Prod" >> /etc/httpd/conf/httpd.conf && \
	echo "ServerSignature Off" >> /etc/httpd/conf/httpd.conf

EXPOSE 80 443

CMD ["/usr/sbin/httpd", "-DFOREGROUND"]
