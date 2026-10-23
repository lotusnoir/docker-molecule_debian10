# Docker Image with Debian 10 base image

This repo was created in order to test ansible roles with molecule.

## Build it locally

### Build

  docker build -t debian10img .

### Run

  docker run -d --name debian10con \
  --privileged \
  --cgroupns=host \
  --volume=/sys/fs/cgroup:/sys/fs/cgroup:rw debian10img

### Test

  docker exec debian10con systemctl is-system-running --wait

### Explore

  docker exec -it debian10con bash

## Use it from dockerhub

    https://hub.docker.com/repository/docker/lotusnoir/ansible_molecule_test_images:debian10
