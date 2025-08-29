# PortSwigger CSAT System

A production-ready Customer Satisfaction (CSAT) feedback system that addresses the issue of inaccurate CSAT scores caused by confusing UI design. This system implements UX best practices with the highest score (5) prominently displayed at the top to reduce accidental low scores.

## 🎯 Problem Solved

**Original Issue**: Customers were clicking the wrong CSAT ratings due to poor UI design, resulting in inaccurate feedback data.

**Solution**: 
- Redesigned UI with excellent rating (5) prominently displayed first
- Clear visual hierarchy and intuitive rating flow  
- Mobile-responsive design for all devices
- Seamless Salesforce integration for data collection

## ✨ Features

- **Intuitive Rating Interface**: 5-star rating with "Excellent" prominently displayed
- **Salesforce Integration**: Automatic submission to Salesforce CSAT objects
- **Security First**: Rate limiting, CORS protection, input sanitization
- **Production Ready**: Docker containerization, health checks, logging
- **Mobile Optimized**: Responsive design for all screen sizes
- **Real-time Feedback**: Immediate confirmation and thank you message

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- Salesforce org with CSAT_Survey__c custom object
- Connected App configured in Salesforce

### Installation

```bash
# Clone and setup
git clone <repository>
cd csat-system
npm install

# Configure environment
cp .env.example .env
# Edit .env with your Salesforce credentials

# Start development server
npm run dev
```

### Docker Deployment

```bash
# Build and run with Docker Compose
docker-compose up -d

# Check health
curl http://localhost:3000/health
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SALESFORCE_INSTANCE_URL` | Your Salesforce org URL | Yes |
| `SALESFORCE_CLIENT_ID` | Connected App Consumer Key | Yes |
| `SALESFORCE_CLIENT_SECRET` | Connected App Consumer Secret | Yes |
| `SALESFORCE_USERNAME` | Salesforce username | Yes |
| `SALESFORCE_PASSWORD` | Salesforce password | Yes |
| `SALESFORCE_SECURITY_TOKEN` | User security token | Yes |
| `PORT` | Server port (default: 3000) | No |
| `ALLOWED_ORIGINS` | CORS allowed origins | No |

### Salesforce Setup

1. **Create Custom Object**: `CSAT_Survey__c`
   - `Case__c` (Lookup to Case)
   - `Rating__c` (Number, 1-5)  
   - `Comments__c` (Long Text Area)
   - `Submission_Date__c` (DateTime)
   - `User_Agent__c` (Text, 255 chars)

2. **Create Connected App**:
   - Enable OAuth Settings
   - Callback URL: `https://your-domain.com/oauth/callback` 
   - Selected OAuth Scopes: `Access and manage your data (api)`

3. **Configure User Permissions**:
   - Grant API access to integration user
   - Assign appropriate permission sets

## 📊 Usage

### Basic Implementation

```html
<!-- Embed in email or webpage -->
<a href="https://your-csat-domain.com/?case=CS-001234&agent=John Smith">
  Please rate your support experience
</a>
```

### Salesforce Email Template Integration

```html
<p>Hi {!Case.Contact.FirstName},</p>
<p>Your case {!Case.CaseNumber} has been resolved.</p>
<p><a href="https://csat.portswigger.net/?case={!Case.CaseNumber}&agent={!Case.Owner.Name}" 
   style="background: #667eea; color: white; padding: 12px 24px; text-decoration: none; border-radius: 6px;">
   Rate Your Experience
</a></p>
```

### API Integration

```javascript
// Submit feedback programmatically
const response = await fetch('/api/feedback', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    caseNumber: 'CS-001234',
    rating: 5,
    feedback: 'Great support!',
    timestamp: new Date().toISOString()
  })
});
```

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Customer      │───▶│   CSAT System   │───▶│   Salesforce    │
│   Email/Web     │    │   (Node.js)     │    │   CSAT Object   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │   Health Check  │
                       │   Monitoring    │
                       └─────────────────┘
```

## 🔒 Security Features

- **Helmet.js**: Security headers and XSS protection
- **Rate Limiting**: Prevents abuse (100 requests/15min per IP)
- **CORS Protection**: Configurable allowed origins  
- **Input Sanitization**: Prevents injection attacks
- **Environment Variables**: Sensitive data protection
- **Non-root Docker**: Container security best practices

## 📈 Monitoring & Analytics

### Health Endpoints

```bash
# Check system health
GET /health

# Response
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "salesforceConnected": true
}
```

### Metrics to Track

- **Response Rate**: CSAT form completion rate
- **Score Distribution**: Rating breakdown (1-5 stars)
- **Response Time**: Form load to submission time
- **Error Rates**: Failed submissions and API errors

### Salesforce Reports

Create reports on `CSAT_Survey__c` to track:
- Average satisfaction by agent
- Trends over time  
- Low score alert workflows
- Response volume by case type

## 🚀 Deployment

### Production Checklist

- [ ] Configure all environment variables
- [ ] Set up Salesforce Connected App
- [ ] Configure SSL certificates  
- [ ] Set up monitoring and alerting
- [ ] Test email integration
- [ ] Verify mobile responsiveness
- [ ] Load test the application

### Docker Production Deploy

```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  csat-app:
    image: csat-system:latest
    environment:
      - NODE_ENV=production
    ports:
      - "3000:3000"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## 🔍 Troubleshooting

### Common Issues

**Salesforce Authentication Failed**
```bash
# Check credentials and security token
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=password&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&username=YOUR_USERNAME&password=YOUR_PASSWORD_WITH_TOKEN"
```

**CSAT Not Saving**
- Verify `CSAT_Survey__c` object exists
- Check field-level security permissions
- Review Salesforce debug logs

**CORS Errors**
- Add your domain to `ALLOWED_ORIGINS`
- Verify Content-Security-Policy headers

## 📊 Expected Impact

Based on the original problem statement:

- **Reduced Inaccurate Ratings**: Better UI design prevents accidental low scores
- **Increased Response Rates**: Improved user experience encourages completion
- **Better Data Quality**: More accurate CSAT data for decision making
- **Time Savings**: Automated collection reduces manual processing
- **Improved Customer Experience**: Professional, responsive feedback system

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)  
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For questions or support:
- Create an issue in this repository
- Contact the PortSwigger GTM team
- Email: gtm-team@portswigger.net

---

**Built with ❤️ by the PortSwigger GTM AI Bootcamp Team**