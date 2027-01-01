---
layout: writeup
title: "Lockpick-4 — HTB Sherlock Writeup"
name: "Lockpick-4"
category: "MALWARE ANALYSIS"
difficulty: "Insane"
platform: "HTB"
os: "Windows"
reading_time: 10
date: "2026-07-11 14:48:15 -04:00"
image: "/assets/images/writeups/lockpick4/lockpick4.png"
description: "An in-depth investigation of the Lockpick-4 sherlock from HackTheBox (HTB)"

#stuff
summary: |
         Forela.org’s IT Helpdesk has been receiving reports from employees experiencing unusual behaviour on their Windows systems. Within 30 minutes, the number of affected systems increased drastically, with employees unable to access their files or run essential business applications. An ominous ransom note appeared on many screens, asking the users to communicate with the ransomware group's customer service department. It became apparent that Forela.org was under a significant ransomware attack.

As a member of Forela.org's Incident Response (IR) team, you have been assigned a critical task. A ticket has been created for you to reverse engineer the ransomware that has compromised Forela.org’s Windows systems. Your objective is to fully understand the ransomware’s capabilities and extract any Indicators of Compromise (IOCs) to feed into the organization’s detection tools, preventing further infection.

#stuff
overview_title: "Blind Analysis"
overview:
  - |
    Text
  - |
    Text
  - |
    Text

#stuff
side_notes:
  - |
    Text
  - |
    Text
  - |
    Text

#stuff
cards:
  card1:
    card_title: "question 01"
    question: "what is the md5 hash of the first file the ransomware writes to disk?"
    answer: "2c92c3905a8b978787e83632739f7071"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card2:
    card_title: "question 02"
    question: "what is the string that the ransomware uses to check for local administrator privileges?"
    answer: "s-1-5-32-544"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card3:
    card_title: "question 03"
    question: "what is the mitre att&ck id for the technique used by the threat actor to elevate their privileges?"
    answer: "t1218.003"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card4:
    card_title: "question 04"
    question: "the ransomware starts a process using a signed binary, what is the full name of the signer?"
    answer: "microsoft corporation"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card5:
    card_title: "question 05"
    question: "what is the final payload's entry point function?"
    answer: "servicecrtmain"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card6:
    card_title: "question 06"
    question: "how many anti-debugging techniques does the ransomware implement and what is the windows api function that the final technique leverages?"
    answer: "3, setunhandledexceptionfilter"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card7:
    card_title: "question 07"
    question: "the ransomware targets files with specific extensions, what is the list of extensions targeted in the exact order as the ransomware configuration stores them?"
    answer: ".doc, .docx, .xls, .xlsx, .ppt, .pptx, .pdf, .txt, .csv, .rtf"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card8:
    card_title: "question 08"
    question: "what is the fqdn of the ransomware server the malware connects to?"
    answer: "api.ltchealthcare.co"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card9:
    card_title: "question 09"
    question: "what is the mitre att&ck id the ransomware uses to run its final payload?"
    answer: "t1574.001"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card10:
    card_title: "question 10"
    question: "what is the full url including port number of the ransomware groups customer service portal?"
    answer: "yrwm7tdvrtejpx7ogfhax2xuxkqejp2qjb634qwwyoyabkt2eydssrad.onion:9001"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card11:
    card_title: "question 11"
    question: "what is the file extension used to store the newly encrypted files?"
    answer: ".evil"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

#stuff
notes:
  - |
    Text
  - |
    Text
  - |
    Text

#stuff
configure:
  prompt: ">"

#<img src="/assets/images/writeups/lockpick4/brutus.png loading="lazy">
---
{% include writeup-data.html %}