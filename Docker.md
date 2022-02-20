The development environment for this code is available as a Docker container. Brief instructions are use are given below.

## Docker setup

- Install Docker (e.g. on Ubuntu: `sudo apt install docker.io`).
- [Login to the GitHub package repository using your GitHub credentials.](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)

## Using the remote development plug-in for Virtual studio code.

- Install Virtual studio code and the remote development plug-in.
- Clone the repository code.
- When prompted click to reopen the repository in a container.
- Alternatively, run the reopen and rebuild command from the remote development plug-in. 
- A new VS code window should open with the built development environment. 
- This container can then be accessed programmatically as for other Docker containers. 

## Manual usage

Run the following (docker may require the use of `sudo`):

```bash
docker pull ghcr.io/epiforecasts/covid19-uk-nowcasts-projections:main
docker tag ghcr.io/epiforecasts/covid19-uk-nowcasts-projections:main covid19-uk-nowcasts-projections
```
To run the docker image in the background run:

``` bash
sudo docker run -d --name covid19-uk-nowcasts-projections covid19-uk-nowcasts-projections tail -f /dev/null
```

To mount a folder first set paths on the local and docker container and then use the mount option (`--mount ${WORKSPACE}`) with `docker run`

``` bash
export WORKSPACE=source=$(realpath ~)/covid19-uk-nowcasts-projections,target=/workspaces/covid19-uk-nowcasts-projections,type=bind,consistency=cached
```

To access the command line (or R scripts replacing bash with `Rscript`) run the following:

``` bash
sudo docker exec -ti covid19-uk-nowcasts-projections bash
```