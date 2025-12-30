# N8N Docker Setup with Chat Hub - Linux Mint XFCE

## System Information
- **HP Elite SFF** with 20GB RAM (8GB x2 + 2GB x2)
- **Linux Mint XFCE**
- Current issue: N8N installed via npm with Node.js version conflict

## Target Versions (Latest as of December 29, 2024)
- **N8N**: 2.1.0-beta (includes AI Chat Hub feature)
- **Docker Engine**: 27.5.0 or later
- **Node.js** (bundled in N8N Docker): 20.x LTS

## Important: Chat Hub Feature
N8N's AI Chat Hub feature is available starting from version 2.1.0 beta. This centralized chat interface allows you to:
- Chat with multiple AI models (OpenAI, Anthropic, Google, etc.)
- Create custom AI agents
- Interact with your N8N workflows through chat
- Switch between models mid-conversation

---

## Step 1: Stop N8N Process
```bash
# Stop any running N8N process
pkill -f n8n

# Verify N8N is stopped (should show no results)
ps aux | grep n8n
```

---

## Step 2: Remove npm-installed N8N
```bash
# Remove N8N globally
sudo npm uninstall -g n8n

# Verify N8N command is removed (should show "command not found")
which n8n
n8n --version

# Backup existing N8N data (optional but recommended)
mv ~/.n8n ~/.n8n.backup
```

---

## Step 3: Remove Node.js Version 18
```bash
# Check current Node.js version
node --version

# Remove Node.js and npm
sudo apt remove nodejs npm
sudo apt autoremove
sudo apt autoclean

# Remove remaining Node.js files
sudo rm -rf /usr/local/bin/node
sudo rm -rf /usr/local/bin/npm
sudo rm -rf /usr/local/lib/node_modules
sudo rm -rf ~/.npm
sudo rm -rf /usr/local/include/node
sudo rm -rf ~/.cache/node

# Verify complete removal (should show "command not found")
node --version
npm --version
which node
which npm
```

---

## Step 4: Update Docker to Version 27.5.0+
```bash
# Update package index
sudo apt update

# Upgrade Docker to latest version
sudo apt install --only-upgrade docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify Docker version (should be 27.5.0 or higher)
docker --version

# Verify Docker Compose version
docker compose version

# Enable Docker to start on boot
sudo systemctl enable docker
sudo systemctl start docker

# Add current user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Test Docker installation
docker run hello-world

# Clean up test container
docker rm $(docker ps -aq --filter ancestor=hello-world)
```

---

## Step 5: Install N8N 2.1.0 Beta with Chat Hub
```bash
# Create dedicated directory for N8N
mkdir -p ~/n8n
cd ~/n8n

# Create docker-compose.yml file
cat > docker-compose.yml << 'EOF'
version: "3.8"

services:
  n8n:
    image: n8nio/n8n:2.1.0-beta
    container_name: n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - NODE_ENV=production
      - GENERIC_TIMEZONE=America/New_York
      - N8N_RUNNERS_ENABLED=true
    volumes:
      - ~/.n8n:/home/node/.n8n
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:5678/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
EOF

# Pull N8N 2.1.0 Beta Docker image
docker compose pull

# Start N8N container
docker compose up -d

# Verify N8N container is running
docker compose ps

# View N8N logs
docker compose logs -f n8n
```

---

## Step 6: Verify Auto-Start Configuration
```bash
# Verify Docker service is enabled (should show "enabled")
sudo systemctl is-enabled docker

# Check Docker service status (should show "active")
sudo systemctl status docker

# The "restart: always" policy ensures N8N starts automatically when Docker starts
```

---

## Step 7: Test System Reboot
```bash
# Reboot to test auto-start
sudo reboot

# After reboot, verify Docker is running
sudo systemctl status docker

# Verify N8N container started automatically
docker ps | grep n8n

# Check N8N logs
cd ~/n8n
docker compose logs n8n
```

---

## Step 8: Access N8N Web Interface and Chat Hub
Open your web browser and navigate to:
```
http://localhost:5678
```

1. Create your admin account
2. Look for the **Chat** option in the navigation bar
3. Configure your AI model API keys (OpenAI, Anthropic, Google, etc.)
4. Start chatting with AI models or create custom agents

---

## Management Commands

### View N8N Status
```bash
cd ~/n8n
docker compose ps
```

### View N8N Logs
```bash
cd ~/n8n
docker compose logs -f n8n
```

### Stop N8N
```bash
cd ~/n8n
docker compose stop
```

### Start N8N
```bash
cd ~/n8n
docker compose start
```

### Restart N8N
```bash
cd ~/n8n
docker compose restart
```

### Update to Stable N8N 2.x When Available
```bash
cd ~/n8n

# Edit docker-compose.yml and change image version
sed -i 's/2.1.0-beta/2.1.0/g' docker-compose.yml

# Pull latest stable image
docker compose pull

# Recreate container
docker compose up -d

# Verify version
docker exec n8n n8n --version
```

### Check N8N Version
```bash
docker exec n8n n8n --version
```

### Complete Removal
```bash
cd ~/n8n

# Stop and remove container
docker compose down

# Remove N8N image
docker rmi n8nio/n8n:2.1.0-beta

# Remove data (backup first!)
rm -rf ~/.n8n
```

---

## Configuration Notes

**Change Timezone:**
Edit `~/n8n/docker-compose.yml` and change:
```yaml
- GENERIC_TIMEZONE=America/New_York
```
Common options: `America/Los_Angeles`, `America/Chicago`, `Europe/London`, `UTC`

**Change Port:**
Edit `~/n8n/docker-compose.yml` and change:
```yaml
ports:
  - "8080:5678"
```
Then access at `http://localhost:8080`

**Restore Old N8N Data:**
If you backed up your data:
```bash
# Stop N8N
cd ~/n8n
docker compose stop

# Restore backup
rm -rf ~/.n8n
mv ~/.n8n.backup ~/.n8n

# Start N8N
docker compose start
```

---

## Setting Up Chat Hub

After installation, configure Chat Hub:

1. **Navigate to Chat Hub:**
   - Click "Chat" in the left navigation bar

2. **Add AI Provider Credentials:**
   - Go to Settings → Chat Hub
   - Add API keys for your preferred providers:
     - OpenAI (GPT-4, GPT-3.5)
     - Anthropic (Claude)
     - Google (Gemini)
     - Any other supported providers

3. **Create Personal Agents:**
   - Click "Personal Agents" → "+ New Agent"
   - Define name, description, system prompt
   - Select preferred model
   - Configure tool access
   - Save

4. **Use Workflow Agents:**
   - Build workflows with Chat Trigger node
   - Enable "Make Available in n8n Chat"
   - Add AI Agent node with streaming enabled
   - Activate workflow
   - Agent appears in Chat Hub model selector

---

## Why This Configuration

1. **N8N 2.1.0 Beta** - Latest version with Chat Hub feature
2. **Docker 27.5.0+** - Latest stable Docker version
3. **Docker Compose** - Easier management than raw Docker commands
4. **restart: always** - Automatic startup on system boot
5. **N8N_RUNNERS_ENABLED=true** - Enhanced security (v2.0 default)
6. **Node.js 20.x** - Bundled in Docker image, isolated from host
7. **20GB RAM** - More than sufficient for N8N and Chat Hub
8. **Health checks** - Monitors N8N availability
9. **Persistent storage** - Data saved in `~/.n8n` on host

---

## Verification Checklist
- [ ] npm N8N removed (`n8n` command not found)
- [ ] Node.js 18 removed (`node` command not found)
- [ ] Docker 27.5.0+ installed (`docker --version`)
- [ ] Docker enabled on boot (`systemctl is-enabled docker`)
- [ ] N8N 2.1.0-beta container running (`docker ps`)
- [ ] N8N accessible at http://localhost:5678
- [ ] Chat Hub visible in navigation bar
- [ ] After reboot, N8N starts automatically
- [ ] N8N version is 2.1.0-beta (`docker exec n8n n8n --version`)

---

## Important Notes About Beta Version

**What "Beta" Means:**
- N8N 2.1.0 beta includes the new Chat Hub feature
- Beta versions may have bugs or instability
- Features may change before stable release
- Good for testing and early adoption
- Your data is still persistent and safe

**When Stable 2.1.0 Releases:**
Simply edit the docker-compose.yml file to change `2.1.0-beta` to `2.1.0`, then run `docker compose pull` and `docker compose up -d` to upgrade.

**Rollback to Stable 1.119.2:**
If you experience issues with the beta:
```bash
cd ~/n8n
# Edit docker-compose.yml and change to 1.119.2
sed -i 's/2.1.0-beta/1.119.2/g' docker-compose.yml
docker compose pull
docker compose up -d
```
Note: You will lose Chat Hub feature if you rollback.

---

## Troubleshooting

**N8N Container Won't Start:**
```bash
# Check logs
cd ~/n8n
docker compose logs n8n

# Check if port 5678 is in use
sudo netstat -tulpn | grep 5678
```

**Can't Access N8N in Browser:**
```bash
# Verify container is running
docker ps | grep n8n

# Test connection
curl http://localhost:5678
```

**Chat Hub Not Visible:**
```bash
# Verify you're running 2.1.0 beta
docker exec n8n n8n --version

# Check if beta image was pulled correctly
docker images | grep n8n
```

**N8N Doesn't Start After Reboot:**
```bash
# Check Docker service
sudo systemctl status docker

# Manually start if needed
sudo systemctl start docker
cd ~/n8n
docker compose up -d
```

**Permission Errors:**
```bash
# Fix Docker permissions
sudo usermod -aG docker $USER
newgrp docker
```