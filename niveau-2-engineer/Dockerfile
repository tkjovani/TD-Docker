FROM wordpress:latest

# Vérification périodique que le serveur Apache/WordPress répond bien
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
