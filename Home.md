Loaded microservice applications for doing different kinds of POC. This is a sample Employee System which is designed to understand the microservices nature and behavior.

## Purpose

The purpose of creating this application is to provide an individual, a holistic idea of microservice architecture, it's working, and its setup.


## Preliminary

- Please work in a group
    - If we are remote, we have break out rooms!
    - We will be running a lot of instances
    - Dev-ops is maddening
- We will let a fun service decide your teamname: http://creativityforyou.com/combomaker.html
- Select a leader of your group, they will need a public Github account and generate a token
- The leader should provide a token to the administrator, via virtual chat, slack, or email


## 🏗️ Architecture Overview

The application is composed of **3 independent microservices**, each running in its own container:

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
│                   http://<host>:3000                        │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Service 1 – React UI                           │
│         Node.js 20 + Express + Vite + React 18              │
│              Port: 3000                                     │
│   Proxies /api/* → attendance-service:8080                  │
└─────────────────────┬───────────────────────────────────────┘
                      │ Internal Docker/K8s Network
                      ▼
┌─────────────────────────────────────────────────────────────┐
│           Service 2 – Attendance REST API                   │
│         Spring Boot 3.2.5 + Java 17 + Hibernate             │
│              Port: 8080                                     │
│   Exposes /api/v1/attendance endpoints                      │
└─────────────────────┬───────────────────────────────────────┘
                      │ JDBC
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Service 3 – MySQL Database                     │
│                    MySQL 8.0                                │
│              Port: 3306                                     │
│         Persistent Volume (K8s PVC / Docker Volume)         │
└─────────────────────────────────────────────────────────────┘
```
