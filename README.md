# 🤖 Multi-Agent Sales Development Representative System

An intelligent, AI-powered sales automation system that generates, optimizes, and sends personalized cold outreach emails using multiple specialized AI agents.

## ✨ Features

- **🎯 Multi-Agent Architecture**: Three distinct sales agents with different writing styles (Professional, Engaging, Concise)
- **🧠 Intelligent Email Selection**: AI-powered selection of the most effective email variant
- **📧 Automated Email Formatting**: Automatic subject line generation and HTML conversion
- **📬 Email Delivery**: Seamless integration with SendGrid for professional email delivery
- **⚡ Parallel Processing**: Simultaneous generation of multiple email variants for efficiency
- **🔧 Function Tools**: Extensible system with custom tools and agent handoffs

## 🚀 Quick Start

### Prerequisites

- Python 3.12+
- OpenAI API key
- SendGrid API key

### 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd multi-agent-sales-automation
   ```

2. **Install dependencies using uv**
   ```bash
   uv sync
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   SENDGRID_API_KEY=your_sendgrid_api_key_here
   ```

4. **Configure email addresses**
   Update the email addresses in the notebook:
   - Change `from_email` to your verified SendGrid sender
   - Update `to_email` with your recipient address

## 🏗️ System Architecture

### 🤵 Sales Agents
- **Professional Agent**: Writes formal, serious cold emails
- **Engaging Agent**: Creates witty, humorous emails with personality
- **Concise Agent**: Generates brief, to-the-point messages

### 🎭 Specialized Agents
- **Sales Picker**: Selects the most effective email from generated variants
- **Subject Writer**: Crafts compelling email subject lines
- **HTML Converter**: Transforms plain text to beautiful HTML emails
- **Email Manager**: Orchestrates formatting and sending process

### 👔 Orchestration
- **Sales Manager**: Master agent that coordinates the entire workflow

## 📋 Usage

### 🎮 Basic Usage

Run the Jupyter notebook `sdrsystem.ipynb` to:

1. **Generate Multiple Email Variants**
   ```python
   # Parallel generation of different email styles
   results = await asyncio.gather(
       Runner.run(sales_agent1, "Write a cold sales email"),
       Runner.run(sales_agent2, "Write a cold sales email"),
       Runner.run(sales_agent3, "Write a cold sales email"),
   )
   ```

2. **AI-Powered Email Selection**
   ```python
   # Let AI pick the best email
   best_email = await Runner.run(sales_picker, all_emails)
   ```

3. **Automated Email Processing**
   ```python
   # Full automated workflow
   message = "Send out a cold sales email addressed to Dear CEO from Alice"
   result = await Runner.run(sales_manager, message)
   ```

### 🎨 Email Styles

**Professional Style** 📊
- Formal tone
- Business-focused language
- Traditional structure

**Engaging Style** 🎉
- Humorous and witty
- Emoji usage
- Conversational tone

**Concise Style** ⚡
- Brief and direct
- Action-oriented
- Time-conscious messaging

## 🛠️ Technology Stack

- **🧠 AI Framework**: OpenAI Agents SDK
- **📧 Email Service**: SendGrid API
- **🐍 Language**: Python 3.12+
- **📦 Package Manager**: uv
- **🔄 Async Processing**: asyncio
- **📊 Environment**: Jupyter Notebook

## 🔧 Configuration

### 🔑 API Keys Setup

1. **OpenAI API Key**: Required for AI agent functionality
2. **SendGrid API Key**: Required for email delivery

### 📧 Email Configuration

Update email addresses in the notebook cells:
- Sender email (must be verified with SendGrid)
- Recipient email addresses
- Email templates and styling

## 📈 Features Overview

| Feature | Description | Agent Responsible |
|---------|-------------|-------------------|
| 📝 Email Generation | Creates multiple email variants | Sales Agents 1-3 |
| 🎯 Email Selection | Picks the most effective variant | Sales Picker |
| 📋 Subject Creation | Generates compelling subject lines | Subject Writer |
| 🎨 HTML Formatting | Converts to beautiful HTML | HTML Converter |
| 📬 Email Delivery | Sends formatted emails | Email Manager |
| 🎼 Orchestration | Manages entire workflow | Sales Manager |

## 🎯 Use Cases

- **Cold Outreach Campaigns**: Automated prospecting emails
- **A/B Testing**: Generate multiple variants for testing
- **Personalized Messaging**: Tailored emails for different audiences
- **Sales Team Automation**: Streamline SDR workflows
- **Lead Generation**: Consistent, professional outreach

## 🚦 Getting Started with the Notebook

1. Open `sdrsystem.ipynb` in Jupyter
2. Run cells sequentially to understand the system
3. Modify agent instructions for your specific use case
4. Update email templates and company information
5. Test with your SendGrid configuration

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## ⚠️ Disclaimer

Please ensure compliance with:
- CAN-SPAM Act
- GDPR regulations
- Your email service provider's terms
- Recipient consent and preferences

