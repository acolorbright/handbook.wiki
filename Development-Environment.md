Each project is different, but there are a few tools that are almost ubiquitous across our projects and worthwhile setting up early.

## Tools
- [ ] Create an account on [GitHub](https://github.com/join) or [add your ACB email address](https://github.com/settings/emails) to your existing account
- [ ] Install or update [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [ ] Configure name and email address for Git:<br/>`$ git config --global user.name "Jane Doe"`<br/>`$ git config --global user.email jane@acolorbright.com`
- [ ] Download and install the latest LTS version of [Node.js](https://nodejs.org/en/download/) (includes npm)
- [ ] Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) and follow the instructions to log in (requires a [Heroku account](https://signup.heroku.com/))
- [ ] Install Docker for [Mac](https://docs.docker.com/docker-for-mac/install/) or [Windows](https://docs.docker.com/docker-for-windows/install/) (requires a [Docker Hub account](https://hub.docker.com/signup))
- [ ] Install the `sem` CLI for Semaphore: `curl https://storage.googleapis.com/sem-cli-releases/get.sh | bash`

## Notes
- If you notice Docker taking up a lot of CPU resources after installation, go to Docker → Preferences → Advanced Settings and lower the number of available CPUs to 1.

- After using Docker for a longer period of time, particularly when rebuilding containers often or switching projects, you may notice a lot of disk space is being used. This is normal and Docker works this way by design. The Docker CLI provides various tools for cleaning up images, containers and volumes such as:
[`docker system prune`](https://docs.docker.com/engine/reference/commandline/system_prune/)
[`docker rm`](https://docs.docker.com/engine/reference/commandline/rm/)
[`docker rmi`](https://docs.docker.com/engine/reference/commandline/rmi/)