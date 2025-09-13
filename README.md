# Call-Centre-Dashboard
A comprehennsive Power BI dashboard for analyzing call centre performance, customer sentiment and operational effiiency across multiple channels and locations.

## Project Overview
This interactive Power BI Dashboard provides real time insights into call center operations, helping stakeholders make data driven decisions to improve customer service and operational efficiency.

Key Perfomance Indicators
Metric                 Values    Description
Total Calls            32.94K    Total number of calls processed
Call Duration(Hours)   13.74K    Cumulative call time in hours
Call Duration(Minutes) 824.22K   Cumulative call time in minutes
Average Call Duration  25.02min  Mean duration per call
Response Time          75.26%    Percentage of calls answered within target time

##Dashboard Preview
![WhatsApp Image 2025-09-13 at 01 11 58_6f9f1019](https://github.com/user-attachments/assets/ce016461-c708-425b-95a1-7227da5b51ff)

![WhatsApp Image 2025-09-13 at 01 13 22_e7c8b339](https://github.com/user-attachments/assets/9171043a-f6e6-4e90-b123-ddbd44f1dc3d)


## Features and Visualisations
Multi Channel Analysis
Call- Center : 4:4K calls (highest volume channel)
Chatbot : 3.4K calls (automated support)
Email : 3.1K calls (asynchronous support)
Web : 2.7K calls (on-line interactions)

## Geographic Distribution
Interactive US map showing call volume by state
Heat map visualisation for quick regional insights.
State-level performance comparison

## Sentiment Analysis
11.K Negative sentiment calls
8.8K Neutral sentiment calls
6.0K Very Negative sentiment calls
3.9K Positive sentiment calls
3.2K Very Positive sentiment calls

## Call Centre Performance
Los Angeles : 14K calls (top performer)
Baltimore : 11K calls
Chicago : 5K calls
Denver : 3K calls

### Technical Implementation
# Key DAX Measures Created
// Average Call Duration
Average Call Duration =
AVERAGE('Call Data' [Call Duration Minutes])

// Response Time Percentage
Response Time % =
DIVIDE(
    COUNTRIWS(FILTER('Call Data', 'Call Data'[Response Time] <= 30)),
    COUNTROWS('Call Data')
    ) * 100

// Total Calls by Channel
Total Calls by Channel =
CALCULATE(
      COUNTROWS('Call Data'),
      ALLEXCEPT('Call Data', 'Call Data'[Channel])
)

## Key Insights anD Business Value
Operational Insights:
Channel Optimization : Call Center remains the primary channel , suggesting  potential for didgital channel migration
Geographic Patterns : Western states show higher call volumes, indicating regional service demands
Sentiment Trends : 33.7% negative sentiment calls present improvement opportunities

Performance Metrics
Efficiency : 25-minute average call duration provides baseline for optimization
Coverage : 75.26% response rate indicates room for improvement in service levels
Scale : 32.94K total calls demonstrate significant operational volume

### Actionable Recommendations
Improved Response Times : Target increasing from 75.26% to 85%+
Channel Migration : Promote self service options to reduce call center load
Regional Focus : Deploy additional resources to high volume states
Sentiment Analysis : Implement proactive measures for negative sentiment reduction


### Data Sources and Requirements
Expected Data Schema

--- Call Data Table Structure
CallID (Primary Key)
CallDate (Date)
CallDuration (Minutes)
Channel (Text : Call- Center, Chatbot, E-mail, Web)
State( Text : US State abbreviation)
CallCentre (Text : Location Name)
Sentiment (Text : Very Negative, Negative, Neutral, Positive, Very Positive)
CallReason ( Text: Billing Questions, Payments, Service Issues)
ResponseTime (Minutes)


## Contact and Support
Project Maintainer : Okparaji Wisdom
E-mail : wisdomokparaji@gmail.com
LinkedIn : Okparaji Wisdom

### Show Your Support
If this project helped you, please consider:
- Starring this repository
- Forking for your own projects
- Sharing with this network , Providing feedback and suggestions


## Last Updated: September 2025


  



##
