# deploy_hermes_agent

```
#!/bin/bash
#
# deploy-hermes-agent.sh — Deploy Hermes Agent on Orange Pi (ARM64) via Docker
# Pulls official pre-built image, configures Telegram bot integration.
#
# Usage:
#   chmod +x deploy-hermes-agent.sh
#   ./deploy-hermes-agent.sh
#
# Prerequisites:
#   - Docker + Docker Compose V2 installed on the Orange Pi
#
set -euo pipefail

HERMES_HOME="${HOME}/.hermes"
IMAGE_NAME="nousresearch/hermes-agent:latest"
COMPOSE_FILE="${HERMES_HOME}/docker-compose.yml"
ENV_FILE="${HERMES_HOME}/.env"
DASHBOARD_PORT=9119

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
BOLD='\033[1m'
NC='\033[0m'

log_info()  { echo -e "${GREEN}[INFO]${NC}  $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }
log_step()  { echo -e "${CYAN}[STEP]${NC}  $*"; }

# --------------------------- Prerequisites ---------------------------
check_prerequisites() {
    log_step "Checking prerequisites..."

    local missing=()

    if ! command -v docker &>/dev/null; then
        missing+=("docker")
    fi
    if ! docker compose version &>/dev/null; then
        missing+=("docker-compose (Docker Compose V2 plugin)")
    fi

    if [ ${#missing[@]} -gt 0 ]; then
        log_error "Missing required tools: ${missing[*]}"
        echo ""
        echo "Install Docker:"
        echo "  curl -fsSL https://get.docker.com | sh"
        echo "  sudo usermod -aG docker \$(whoami)"
        echo "  # Log out and back in, or: newgrp docker"
        exit 1
    fi

    if ! docker info &>/dev/null; then
        log_error "Docker daemon is not running."
        echo "  sudo systemctl start docker"
        echo "  sudo systemctl enable docker"
        exit 1
    fi

    local arch
    arch=$(uname -m)
    if [ "$arch" != "aarch64" ]; then
        log_warn "Architecture: $arch (expected aarch64 for Orange Pi)"
    else
        log_info "Architecture: $arch — ARM64 compatible"
    fi

    log_info "All prerequisites satisfied."
}

# --------------------------- Pull Image ---------------------------
pull_image() {
    log_step "Pulling official Hermes Agent image (ARM64)..."
    log_info "Image: ${IMAGE_NAME} (~1 GB, may take a few minutes)"

    docker pull "${IMAGE_NAME}"

    log_info "Image pulled successfully."
    docker images "${IMAGE_NAME%:*}" --format "  {{.Repository}}:{{.Tag}} — {{.Size}}"
}

# --------------------------- Collect Telegram Config ---------------------------
collect_telegram_config() {
    echo ""
    log_step "Telegram Bot Configuration"
    echo ""
    echo -e "  ${BOLD}You'll manage Hermes through Telegram.${NC}"
    echo "  If you don't have a bot yet:"
    echo "    1. Open Telegram, search @BotFather"
    echo "    2. Send /newbot, follow prompts"
    echo "    3. Copy the token BotFather gives you"
    echo ""

    # --- Bot Token ---
    local tg_token=""
    while [ -z "$tg_token" ]; do
        read -rp "  Telegram Bot Token: " tg_token
        tg_token=$(echo "$tg_token" | xargs)
        if [ -z "$tg_token" ]; then
            log_error "Token cannot be empty."
        fi
    done

    # Validate token format (basic check: <int>:<string>)
    if ! echo "$tg_token" | grep -qE '^[0-9]+:[A-Za-z0-9_-]+$'; then
        log_warn "Token format looks unusual. Proceeding anyway."
    fi

    # Verify token with Telegram API
    log_info "Verifying bot token..."
    local tg_response
    tg_response=$(curl -s "https://api.telegram.org/bot${tg_token}/getMe" 2>/dev/null) || {
        log_error "Cannot reach Telegram API. Check your internet connection."
        exit 1
    }

    local tg_ok
    tg_ok=$(echo "$tg_response" | grep -o '"ok":[[:space:]]*[^,}]*')
    if ! echo "$tg_ok" | grep -qi "true"; then
        log_error "Invalid bot token. Telegram responded:"
        echo "  $tg_response"
        exit 1
    fi

    local bot_name
    bot_name=$(echo "$tg_response" | grep -o '"first_name":"[^"]*"' | head -1 | cut -d'"' -f4)
    log_info "Bot verified: ${bot_name}"

    # --- Chat ID ---
    echo ""
    echo -e "  ${BOLD}Now find your Chat ID:${NC}"
    echo "    1. Open your bot in Telegram: https://t.me/${bot_name}"
    echo "    2. Send any message (e.g. 'hello')"
    echo "    3. Open in browser: https://api.telegram.org/bot${tg_token}/getUpdates"
    echo "    4. Find \"chat\":{\"id\":<number>} — copy that number"
    echo "       (it will be negative for groups, positive for private chat)"
    echo ""
    echo "  Or skip this step — Hermes will accept messages from anyone."
    echo "  Restricting by chat_id is more secure."
    echo ""

    local tg_chat=""
    read -rp "  Your Telegram Chat ID (or press Enter to skip): " tg_chat
    tg_chat=$(echo "$tg_chat" | xargs)

    export TG_TOKEN="$tg_token"
    export TG_CHAT="$tg_chat"
    export TG_BOT_NAME="$bot_name"
}

# --------------------------- Collect LLM Config ---------------------------
collect_llm_config() {
    echo ""
    log_step "LLM Provider Configuration"
    echo ""
    echo "  Hermes needs an LLM backend. Options:"
    echo "    1) OpenRouter (recommended — 200+ models, one key)"
    echo "    2) Nous Portal (all-in-one: LLM + tools + TTS + browser)"
    echo "    3) OpenAI"
    echo "    4) Google Gemini"
    echo "    5) Anthropic"
    echo "    6) Skip (configure later)"
    echo ""

    local provider=""
    while true; do
        read -rp "  Choose provider [1-6]: " provider
        provider=$(echo "$provider" | xargs)
        if [[ "$provider" =~ ^[1-6]$ ]]; then
            break
        fi
        log_error "Enter a number from 1 to 6."
    done

    export LLM_PROVIDER="$provider"

    case "$provider" in
        1)
            echo ""
            echo "  Get a key at: https://openrouter.ai/keys"
            read -rp "  OpenRouter API Key: " LLM_KEY
            LLM_KEY=$(echo "$LLM_KEY" | xargs)
            export LLM_API_KEY="$LLM_KEY"
            export LLM_MODEL="google/gemini-2.0-flash"
            ;;
        2)
            log_info "Nous Portal will be configured after deployment via 'hermes setup --portal'"
            export LLM_KEY=""
            export LLM_MODEL=""
            ;;
        3)
            echo ""
            read -rp "  OpenAI API Key: " LLM_KEY
            LLM_KEY=$(echo "$LLM_KEY" | xargs)
            export LLM_API_KEY="$LLM_KEY"
            export LLM_MODEL="gpt-4o-mini"
            ;;
        4)
            echo ""
            read -rp "  Google API Key: " LLM_KEY
            LLM_KEY=$(echo "$LLM_KEY" | xargs)
            export LLM_API_KEY="$LLM_KEY"
            export LLM_MODEL="gemini-2.0-flash"
            ;;
        5)
            echo ""
            read -rp "  Anthropic API Key: " LLM_KEY
            LLM_KEY=$(echo "$LLM_KEY" | xargs)
            export LLM_API_KEY="$LLM_KEY"
            export LLM_MODEL="claude-sonnet-4-20250514"
            ;;
        6)
            log_info "Skipping LLM configuration. Set it up later with:"
            echo "  docker exec hermes hermes setup"
            export LLM_KEY=""
            export LLM_MODEL=""
            ;;
    esac
}

# --------------------------- Configure Environment ---------------------------
configure_env() {
    log_step "Writing environment configuration..."

    mkdir -p "${HERMES_HOME}"

    cat > "${ENV_FILE}" << ENVEOF
# Hermes Agent — Orange Pi (ARM64)
# Generated by deploy-hermes-agent.sh on $(date '+%Y-%m-%d %H:%M')

# =============================================================================
# TELEGRAM
# =============================================================================
TELEGRAM_BOT_TOKEN=${TG_TOKEN}
ENVEOF

    if [ -n "${TG_CHAT}" ]; then
        echo "TELEGRAM_ALLOWED_USERS=${TG_CHAT}" >> "${ENV_FILE}"
    fi

    echo "" >> "${ENV_FILE}"
    echo "# =============================================================================" >> "${ENV_FILE}"
    echo "# LLM PROVIDER" >> "${ENV_FILE}"
    echo "# =============================================================================" >> "${ENV_FILE}"

    case "${LLM_PROVIDER}" in
        1)
            cat >> "${ENV_FILE}" << ENVEOF
OPENROUTER_API_KEY=${LLM_API_KEY}
ENVEOF
            ;;
        3)
            cat >> "${ENV_FILE}" << ENVEOF
OPENAI_API_KEY=${LLM_API_KEY}
ENVEOF
            ;;
        4)
            cat >> "${ENV_FILE}" << ENVEOF
GOOGLE_API_KEY=${LLM_API_KEY}
ENVEOF
            ;;
        5)
            cat >> "${ENV_FILE}" << ENVEOF
ANTHROPIC_API_KEY=${LLM_API_KEY}
ENVEOF
            ;;
        2)
            echo "# Nous Portal — run 'docker exec hermes hermes setup --portal' after start" >> "${ENV_FILE}"
            ;;
    esac

    echo "" >> "${ENV_FILE}"
    echo "# =============================================================================" >> "${ENV_FILE}"
    echo "# TOOL API KEYS (optional — add as needed)" >> "${ENV_FILE}"
    echo "# =============================================================================" >> "${ENV_FILE}"
    echo "# FIRECRAWL_API_KEY=" >> "${ENV_FILE}"
    echo "# EXA_API_KEY=" >> "${ENV_FILE}"
    echo "# FAL_KEY=" >> "${ENV_FILE}"
    echo "# VOICE_TOOLS_OPENAI_KEY=" >> "${ENV_FILE}"

    chmod 600 "${ENV_FILE}"
    log_info "Environment file written: ${ENV_FILE}"
}

# --------------------------- Docker Compose ---------------------------
generate_compose() {
    log_step "Generating docker-compose.yml..."

    cat > "${COMPOSE_FILE}" << COMPOSEEOF
services:
  gateway:
    image: ${IMAGE_NAME}
    container_name: hermes
    restart: unless-stopped
    volumes:
      - ${HERMES_HOME}:/opt/data
    env_file:
      - ${ENV_FILE}
    environment:
      - HERMES_UID=\${HERMES_UID:-$(id -u)}
      - HERMES_GID=\${HERMES_GID:-$(id -g)}
    command: ["gateway", "run"]

  dashboard:
    image: ${IMAGE_NAME}
    container_name: hermes-dashboard
    restart: unless-stopped
    depends_on:
      - gateway
    volumes:
      - ${HERMES_HOME}:/opt/data
    environment:
      - HERMES_UID=\${HERMES_UID:-$(id -u)}
      - HERMES_GID=\${HERMES_GID:-$(id -g)}
    ports:
      - "127.0.0.1:${DASHBOARD_PORT}:9119"
    command: ["dashboard", "--host", "0.0.0.0", "--port", "9119", "--no-open"]
COMPOSEEOF

    log_info "Compose file: ${COMPOSE_FILE}"
}

# --------------------------- Start Services ---------------------------
start_services() {
    log_step "Starting Hermes Agent services..."

    (
        cd "${HERMES_HOME}"
        docker compose -f "${COMPOSE_FILE}" up -d
    )

    sleep 2
    log_info "Services started!"
    echo ""
    docker ps --filter "name=hermes" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
}

# --------------------------- Post-Start ---------------------------
post_start() {
    echo ""
    echo -e "${CYAN}═══════════════════════════════════════════════════════════${NC}"
    echo -e "${GREEN}  Hermes Agent deployed on Orange Pi!${NC}"
    echo -e "${CYAN}═══════════════════════════════════════════════════════════${NC}"
    echo ""
    log_info "Telegram bot:  @${TG_BOT_NAME}"
    log_info "Dashboard:     http://localhost:${DASHBOARD_PORT}"
    log_info "Data dir:      ${HERMES_HOME}"
    log_info "Env file:      ${ENV_FILE}"
    log_info "Compose file:  ${COMPOSE_FILE}"
    echo ""

    if [ "${LLM_PROVIDER}" = "2" ]; then
        log_warn "Nous Portal not yet configured."
        echo "  Run: docker exec hermes hermes setup --portal"
        echo ""
    elif [ "${LLM_PROVIDER}" = "6" ]; then
        log_warn "LLM provider not configured."
        echo "  Run: docker exec hermes hermes setup"
        echo ""
    elif [ -n "${LLM_MODEL:-}" ]; then
        log_info "LLM model:     ${LLM_MODEL}"
        echo ""
    fi

    echo -e "  ${BOLD}Telegram — first message:${NC}"
    echo "  1. Open your bot: https://t.me/${TG_BOT_NAME}"
    echo "  2. Send /start or any message"
    echo ""

    if [ -n "${TG_CHAT}" ]; then
        log_info "Access restricted to chat ID: ${TG_CHAT}"
    else
        log_warn "No chat_id restriction — any Telegram user can talk to the bot."
        echo "  To restrict later, add to ${ENV_FILE}:"
        echo "    TELEGRAM_ALLOWED_USERS=<your_chat_id>"
        echo "  Then: docker restart hermes"
        echo ""
    fi

    echo ""
    log_info "Useful commands:"
    echo ""
    echo "  # Live logs"
    echo "  docker compose -f ${COMPOSE_FILE} logs -f"
    echo ""
    echo "  # Restart (after changing .env)"
    echo "  docker compose -f ${COMPOSE_FILE} restart"
    echo ""
    echo "  # Stop everything"
    echo "  docker compose -f ${COMPOSE_FILE} down"
    echo ""
    echo "  # Interactive setup wizard"
    echo "  docker exec hermes hermes setup"
    echo ""
    echo "  # Check system health"
    echo "  docker exec hermes hermes doctor"
    echo ""
    echo "  # Update to latest image"
    echo "  docker pull ${IMAGE_NAME}"
    echo "  docker compose -f ${COMPOSE_FILE} up -d"
    echo ""

    log_warn "Orange Pi tips:"
    echo "  - Use lightweight models (google/gemini-2.0-flash via OpenRouter)"
    echo "  - Disable unused tools to save memory"
    echo "  - Consider ZRAM for limited RAM:"
    echo "    sudo apt install -y zram-tools"
    echo ""
}

# --------------------------- Cleanup ---------------------------
cleanup() {
    log_step "Stopping and removing containers..."

    if [ -f "${COMPOSE_FILE}" ]; then
        (cd "${HERMES_HOME}" && docker compose -f "${COMPOSE_FILE}" down 2>/dev/null) || true
    else
        docker rm -f hermes hermes-dashboard 2>/dev/null || true
    fi

    docker rmi "${IMAGE_NAME}" 2>/dev/null || true
    log_info "Cleanup done."
}

# --------------------------- Main ---------------------------
main() {
    echo ""
    echo -e "${CYAN}╔═══════════════════════════════════════════════════════════╗${NC}"
    echo -e "${CYAN}║  Hermes Agent — Orange Pi (ARM64) + Telegram Bot        ║${NC}"
    echo -e "${CYAN}╚═══════════════════════════════════════════════════════════╝${NC}"
    echo ""

    case "${1:-}" in
        --cleanup)
            cleanup
            exit 0
            ;;
        --help|-h)
            echo "Usage: $0 [--cleanup|--help]"
            echo ""
            echo "  (no args)   Full deployment with interactive setup"
            echo "  --cleanup   Stop containers and remove image"
            exit 0
            ;;
    esac

    check_prerequisites
    pull_image
    collect_telegram_config
    collect_llm_config
    configure_env
    generate_compose
    start_services
    post_start
}

main "$@"
```
