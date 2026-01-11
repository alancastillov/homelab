# Immich - Family Photo Management

## Overview
Self-hosted photo management with GPU-accelerated ML features for backing up personal and family media.

## Hardware Requirements
- GPU passthrough (CUDA for ML, NVENC for transcoding)
- NFS mount for photo storage (TrueNAS)

## Setup Notes
- Each family member has separate NFS dataset
- GPU requires both CUDA and NVENC device passthrough
- Uses bind mount for transparency

## Configuration
See `.env.example` for required variables.
