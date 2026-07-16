# Minecraft Server Dockerfile
FROM itzg/minecraft-server:latest

# Set the working directory
WORKDIR /data

# Expose the default Minecraft port and RCON port
EXPOSE ${SERVER_PORT}
EXPOSE ${RCON_PORT}

# Health check to ensure the server is running
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD mc-health

# The base image already has the correct entrypoint
# No need to override CMD or ENTRYPOINT