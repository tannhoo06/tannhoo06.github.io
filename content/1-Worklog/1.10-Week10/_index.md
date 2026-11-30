---
title: "Week 10: Ownword: Lightsail, private RDS and sign-in with Cognito"
date: 2026-11-13
weight: 10
description: "16/11-22/11/2026"
chapter: false
pre: " <b>1.10.</b> "
---

16/11-22/11/2026

## Week 10 objectives

- Build the Ownword hosting layer on Amazon Lightsail with a private, encrypted RDS PostgreSQL database.
- Configure email and Google sign-in with Amazon Cognito.

## Tasks for the week

| Day | Task | Start date | Completion date | Reference material |
| --- | --- | --- | --- | --- |
| 2 | - Create the Lightsail host in Singapore<br>- Attach a static IP and create the origin DNS record<br>- Enable VPC peering for Lightsail | 16/11/2026 | 16/11/2026 | [Workshop 5.4 step 1](../../5-workshop/5.4-deploy/) |
| 3 | - Create a private PostgreSQL instance:<br>&emsp;+ Single-AZ, encrypted, in a private subnet<br>&emsp;+ Security Group allows port 5432 only from the Lightsail private IP<br>- Check the connection with `verify-full` TLS | 17/11/2026 | 17/11/2026 | [Workshop 5.4 step 2](../../5-workshop/5.4-deploy/) |
| 4 | - Transfer the source to the host<br>- Bootstrap Ubuntu: Docker, Caddy, firewall<br>- Create the application login and a separate read-only backup login in PostgreSQL | 18/11/2026 | 18/11/2026 | [Workshop 5.4 steps 3–4](../../5-workshop/5.4-deploy/) |
| 5 | - Create the Cognito user pool and public app client<br>- Configure the callback URL and PKCE<br>- Configure Google as an identity provider | 19/11/2026 | 19/11/2026 | [Workshop 5.5 steps 1–2](../../5-workshop/5.5-auth/) |
| 6 | - Deploy the Pre sign-up Lambda that links a verified Google identity to an existing account<br>- Test sign-in with a new account and an existing account<br>- Write and publish my three AWS blog posts (17–19/11) | 20/11/2026 | 20/11/2026 | [Workshop 5.5 step 2](../../5-workshop/5.5-auth/)<br>[My blog posts](../../3-blogsposted/) |

## Week 10 achievements

- Deployed the Lightsail host with a static IP and origin DNS, and peered it with the VPC that holds RDS.
- Created an encrypted, private RDS PostgreSQL instance that accepts connections only from the Lightsail host's private /32, with separate logins for the app and for backups.
- Set up a Cognito user pool with email and password sign-in and Google sign-in, using the OAuth code flow with PKCE.
- Deployed the Pre sign-up Lambda so an existing learner who signs in with Google keeps their WordBoard.
- Published three blog posts on Savings Plans, Session Manager and static websites with CloudFront + OAC.
