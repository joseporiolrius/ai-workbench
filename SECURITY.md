# Security note: the workbench is never public without authentication

Read this before Session 8. It explains one rule of the course:
**pi-web-ui must not be reachable from the internet unless HTTPS and basic-auth are in front of it.**

## What the application can do

pi-web-ui has no login of its own. Anyone who can open the page gets:

- a **terminal tab**: a shell on your VM, as the user of the container;
- an **agent that runs bash**: the assistant executes commands for whoever asks;
- your **`COURSE_VIRTUAL_KEY`**: the application uses it for every model call, so a visitor
  spends your course budget, and can read the key from the environment of the shell.

So an open workbench is a public shell on your machine.

## What a breach costs

- **Your AWS bill**: crypto-mining on the instance until the cost alert fires.
- **Your course key**: stolen, and burned on other people's model traffic.
- **A pivot**: the VM as a base to reach whatever it can reach (the cluster, the gateway,
  other machines).
- **Your time**: incident response, key rotation, a rebuilt machine.

"Nobody knows the URL" does not protect you. Internet-wide scanners find a new HTTP
endpoint soon after ports 80 and 443 open, and bots try every login form they find.

## The rules

1. **Private by default.** Until Session 8 Lab B, reach the workbench only through an SSH
   tunnel (Compose, port 8787) or `kubectl port-forward` (the Helm release). Do not open
   ports 8787 or 6333 in the security group.
2. **The lock exists before the door.** Create the `workbench-basic-auth` Secret while the
   release is still private. The course chart refuses a public Ingress without basic-auth.
3. **Two controls, both mandatory.** HTTPS encrypts the connection. Basic-auth controls
   access. The web ports are open to the whole internet, so you need both.
4. **Prove it.** A request with no credentials must answer 401, and the same request with
   credentials must answer 200. If the first request does not answer 401, the door is open,
   whatever the YAML says.
5. **Never bypass a check.** No `curl -k`, no route by raw IP address, no Ingress without a
   host, no disabled authentication, no second certificate request. An error is a reason to
   stop and diagnose.
6. **Secrets stay out of Git and out of screenshots**: the course key, the password, its
   hash, the TLS key and the deploy key.

## If you think the workbench was open

Tell the professor. Rotate the basic-auth password (Session 8 homework 2) and ask for a new
course key. Read the AWS cost page of your sandbox for unexpected usage.
