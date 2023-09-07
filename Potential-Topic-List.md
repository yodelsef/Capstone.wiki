Here are a couple of topics I ended up picking between.

## Network Baselining & Analysis Tool
A network baselining and analysis tool would be used by a person to easily understand the traffic on their network. This would also include a baselining feature, which makes it easier to detect anomalous traffic.

### Overview
The wire never lies. In other words, all attacks must come through the link connecting the internal network to the internet. This is why it is helpful to capture and analyize network traffic. Over time, this data can be transformed into a baseline. This baseline can be compared against incoming traffic to detect atypical trends. This is interesting to me because I have always liked looking at packets in Wireshark, and I think it would be fun to bring this to the next level.

### Description
The plan for my project is to develop a Linux CLI or Python-based tool. I would like it to have an optional dashboard that can be viewed in Excel. I think there would also be room to explore use of AI in the baselining process. There are also further directions I could take this, such as building out a system to detect anomalies, and/or an IP Address Management feature.

There are a few difficulties with this project. The first would be processing the large amount of data that would be flowing into a system like this. Another difficulty would be the actual development of this tool, as I have not done something like this before. I am not too worried about these issues though, as I think I will be able to get through it with persistence. 

## AI Email Analyis
My second idea is email analysis using AI. I believe that AI could be useful in identifying and quarantining unwanted emails. 

### Overview
There are always many blatant spam and phishing emails that make it into my inbox. Usually within seconds of looking at the email, most knowledgable people can tell these emails are illegitimate. I think that current email filters are failing, and AI might be the answer. This is interesting to me because email has been in mainstream use for over 20 years, and there is still no consistently good system for filtering out blatant spam and phishing emails. 

### Description
The plan for this project is to develop either a Python tool or Linux CLI tool. More research is needed on this as I may also consider working some PowerShell scripts into this for use with Outlook. This tool would need to process certain types of email files, such as EML, MBOX, PST, and other file extensions. I would need to utilize ML at some point in the process to identify and possibly take action on suspicious emails. I also would like to consider some use of an Excel-based dashboard.