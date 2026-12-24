# Image klaster Hadoop lab — direkonstruksi dari riwayat layer image hadoop-lab:3.5.0
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       openjdk-17-jdk-headless \
       curl wget rsync nano less \
       procps iproute2 iputils-ping net-tools ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash master \
    && echo 'master:master' | chpasswd

RUN mkdir -p /var/lib/hadoop/tmp \
             /var/lib/hadoop/hdfs/namenode \
             /var/lib/hadoop/hdfs/datanode \
             /var/lib/hadoop/pids \
             /var/log/hadoop \
    && chown -R master:master /var/lib/hadoop /var/log/hadoop

ARG HADOOP_SHA512=04ab94496cc00c8b7a28d03f6308eff8d2a4e7f37a9da5e8e086e4d6fc990e7a94d661908f6a6136039536efb362614b8aecdef185b5fb8ed588f0b152c7aa16

COPY dist/hadoop-3.5.0.tar.gz /tmp/hadoop-3.5.0.tar.gz
RUN echo "$HADOOP_SHA512  /tmp/hadoop-3.5.0.tar.gz" | sha512sum -c - \
    && tar -xzf /tmp/hadoop-3.5.0.tar.gz -C /opt \
    && ln -sfnT /opt/hadoop-3.5.0 /opt/hadoop \
    && rm -f /tmp/hadoop-3.5.0.tar.gz

COPY configs/core-site.xml configs/hdfs-site.xml configs/mapred-site.xml configs/yarn-site.xml configs/workers /opt/hadoop/etc/hadoop/
COPY configs/bashrc-hadoop-block.txt /opt/lab/bashrc-hadoop-block.txt

RUN JAVA_HOME_DETECTED="$(dirname "$(dirname "$(readlink -f "$(command -v javac)")")")" \
    && sed "s|@JAVA_HOME@|$JAVA_HOME_DETECTED|" /opt/lab/bashrc-hadoop-block.txt >> /home/master/.bashrc \
    && sed "s|@JAVA_HOME@|$JAVA_HOME_DETECTED|" /opt/lab/bashrc-hadoop-block.txt >> /home/master/.profile \
    && printf 'export JAVA_HOME=%s\n' "$JAVA_HOME_DETECTED" >> /opt/hadoop/etc/hadoop/hadoop-env.sh \
    && chown master:master /home/master/.bashrc /home/master/.profile \
    && su - master -c "hadoop version"

USER master
WORKDIR /home/master
CMD ["sleep", "infinity"]
