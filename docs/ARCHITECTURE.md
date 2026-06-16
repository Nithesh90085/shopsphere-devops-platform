# Cloud Native E-Commerce Platform

## Goal

Build a production-grade cloud-native e-commerce platform deployed on AWS using:

* Docker
* Kubernetes
* Terraform
* GitHub Actions
* Prometheus
* Grafana

## High Level Architecture

User
|
v
Frontend
|
v
Backend Services
|
+--> User Service
|
+--> Catalog Service
|
+--> Cart Service
|
+--> Order Service
|
+--> Payment Service
|
+--> Shipping Service
|
v
Database Layer

## Infrastructure

GitHub
|
v
GitHub Actions
|
v
Docker Hub
|
v
AWS EKS
|
v
Kubernetes Cluster

## Monitoring

Prometheus
|
v
Grafana

## Logging

Centralized Logging Stack
