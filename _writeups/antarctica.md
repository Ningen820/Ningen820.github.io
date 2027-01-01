---
layout: writeup
title: "Antarctica — HTB Sherlock Writeup"
name: "Antarctica"
category: "MALWARE ANALYSIS (HTB)"
difficulty: "Medium"
platform: "HTB"
os: "Windows"
reading_time: 10
date: "2026-07-11 14:48:15 -04:00"
image: "/assets/images/writeups/antarctica/antarctica.png"
description: "An in-depth investigation of the Antarctica sherlock from HackTheBox (HTB)"

#stuff
summary: |
         Station 97, a classified research facility in Antarctica, is suspected to have been compromised. Investigators believe that someone outside the company was able to see activity on its internal servers. During a normal audit, a strange line of code was found in the .profile file of the facility's computers, which secretly starts an unknown process. Because the research at Station 97 is so sensitive, the whole facility is on lockdown while a full investigation is conducted. You have been brought in as part of the team that responds to incidents. Your job is to look closely at the recovered binary and figure out how it could leak sensitive information.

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
    question: "what is the md5 hash of the malware?"
    answer: "6bba36e9f169c54e7e353163308a0abc"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card2:
    card_title: "question 02"
    question: "the malware creates a lock on a file to ensure that only one instance of it is running. what is the full path of that file?"
    answer: "/tmp/file.lock"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card3:
    card_title: "question 03"
    question: "the malware checks if a specific module is loaded as part of its anti-vm checks. what is the name of that module?"
    answer: "vboxguest"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card4:
    card_title: "question 04"
    question: "the malware reads the content of files within a specific directory, searching for certain strings as part of its anti-vm checks. what is the full path of this directory?"
    answer: "/sys/class/dmi/id/"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card5:
    card_title: "question 05"
    question: "what is the ssh key that the malware added?"
    answer: "aaaab3 ends with @debian"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card6:
    card_title: "question 06"
    question: "what component of linux does the malware use to watch for file changes?"
    answer: "inotify"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card7:
    card_title: "question 07"
    question: "what file does the malware track for changes?"
    answer: ".bash_history"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card8:
    card_title: "question 08"
    question: "what protocol does the malware use to exfiltrate data to its server?"
    answer: "dns"
    explanation: |
                 Text
    terminal_title: "Text"
    terminal_code1: "Text"
    terminal_output1: |-
      Text
      Text

  card9:
    card_title: "question 09"
    question: "what is the fqdn the malware tries to connect to?"
    answer: "myserver.invalid.com"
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

#<img src="/assets/images/writeups/antarctica/brutus.png loading="lazy">
---
{% include writeup-data.html %}