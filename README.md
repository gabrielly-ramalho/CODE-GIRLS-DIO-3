# CODE-GIRLS-DIO-3
3° DESAFIO DO BOOTCAMP CODE GIRLS DIO - AWS CloudFormation

Este repositório contém minha solução para o desafio da DIO de criar a primeira Stack na AWS utilizando o serviço **CloudFormation**.

## Objetivo 
- Colocar em prática os conhecimentos adquiridos nas aulas sobre AWS CloudFormation.
- Criar recursos de infraestrutura na AWS de forma automatizada, utilizando templates em YAML.
- Documentar o processo de forma clara e organizada.

## O que foi implementado
Criei um **bucket S3** na AWS utilizando um **template em YAML** com o serviço AWS CloudFormation.

 ## Aprendizados
- Entendi melhor como funciona o CloudFormation e como ele facilita a criação de infraestrutura automatizada.
- Pratiquei a criação de templates em YAML.
- Entendi o funcionamento e a importância dos templates JSON e YAML.

 ## Tecnologias e Serviços Utilizados
- AWS CloudFormation
- AWS S3 
- YAML 
- GitHub

## Template

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Template para criar um bucket S3 com CloudFormation

Resources:
  MeuPrimeiroBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: bucket-gabrielly-dio 


