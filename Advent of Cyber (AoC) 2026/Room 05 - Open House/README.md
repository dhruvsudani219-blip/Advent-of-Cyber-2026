# Advent of Cyber 2026 – Open House

**Platform:** TryHackMe  
**Room Creator:** David Ackerman  
**Category:** Open-Source Intelligence (OSINT) / Information Gathering  
**Difficulty:** Beginner

## 1. Room Overview

This room introduces Open-Source Intelligence (OSINT) and demonstrates how publicly available information can be collected and analyzed to understand individuals and organizations.

Through an investigation of the Wareville Gazette website, the room explores how staff information, website crawler instructions, unlinked web pages, and document metadata can reveal useful information.

It also highlights how seemingly unrelated public details can be combined to identify individuals and understand an organization's online presence.

## 2. Learning Objectives

- Understand the meaning and importance of OSINT.
- Identify publicly available information about individuals and organizations.
- Understand the purpose of website crawler guidance files.
- Discover publicly accessible but unlinked web pages.
- Understand document metadata and its security implications.
- Use ExifTool to examine document metadata.
- Correlate information from multiple public sources.

## 3. Key Concepts Learned

### 3.1 Open-Source Intelligence (OSINT)

OSINT is the process of collecting, analyzing, and using information from publicly available sources.

Common OSINT sources include:

- Official websites.
- Social media platforms.
- Public documents and reports.
- Search engines.
- Public directories and organizational pages.
- Website metadata and publicly accessible files.

**Security takeaway:** OSINT does not require breaking into systems or accessing private accounts. Information that is publicly available can still reveal sensitive details about an organization or individual.

### 3.2 Information Gathering from Public Websites

Public organizational websites can reveal useful information about employees and internal structures.

For example, a staff page may expose:

- Employee names.
- Job titles and responsibilities.
- Organizational structure.
- Official email addresses.
- Email address naming patterns.

Attackers can use this information to create convincing phishing messages and impersonate employees or trusted individuals.

**Security takeaway:** Organizations should carefully review the information they publish on their websites.

### 3.3 Robots.txt – Website Crawler Instructions

`robots.txt` is a text file used to provide instructions to web crawlers about which website paths they should or should not access.

A common directive is:

| Directive    | Description                                              |
|--------------|----------------------------------------------------------|
| `User-agent` | Specifies which web crawler the instruction applies to.  |
| `Disallow`   | Requests that crawlers avoid accessing a specified path. |
| `Allow`      | Specifies paths that crawlers are allowed to access.     |

**Important:** Robots.txt is not an access-control mechanism.

A path listed under `Disallow` may still be publicly accessible if someone knows its URL.

**Security takeaway:** Never use robots.txt to protect confidential files or sensitive website directories.

### 3.4 Unlinked Web Pages

An unlinked web page is a page that is not directly linked from the website's visible navigation or other public pages.

Such pages may still be accessible through their URLs.

During the investigation, the room demonstrates how website crawler instructions can provide clues about paths that are not linked from the main website.

**Security takeaway:** A page being hidden from website navigation does not make it private or secure.

### 3.5 Document Metadata

Metadata is information stored within a file that describes details about the document.

Depending on the file format, metadata may contain:

- Author name.
- Username.
- Software used to create the document.
- Creation and modification details.
- Document properties.

The room demonstrates how metadata from a PDF annual report can reveal a username that can be correlated with other publicly available information.

**Security takeaway:** Documents may expose information that is not visible when reading their actual content.

### 3.6 ExifTool

ExifTool is a command-line utility used to read, write, and edit metadata in different file formats, including images and PDF documents.

Example command:

```bash
exiftool annual-report.pdf
```

This command displays available metadata associated with the PDF file.

To inspect a particular metadata field:

```bash
exiftool -Author annual-report.pdf
```

**Security takeaway:** Metadata inspection is useful during OSINT investigations, but organizations should also review and remove unnecessary metadata before publishing documents.

## 4. Practical Investigation – Looking Up Wareville

The room uses the Wareville Gazette website as an OSINT investigation scenario.

### Step 1: Examine the Staff Page

Explore the Gazette's **Our Team** page to identify publicly available employee information.

Information discovered:
- Staff names.
- Job titles.
- Organizational roles.
- Email address format.

**Learning outcome:** Public staff information can help build a profile of an organization and its employees.

### Step 2: Inspect Website Crawler Instructions

Examine the website's crawler guidance file and identify the relevant `Disallow` entry.

**Learning outcome:** Website crawler instructions can reveal paths that are not directly linked from the main website.

### Step 3: Discover the Unlinked Page

Follow the path identified during the investigation to examine the page that is not linked through normal website navigation.

**Learning outcome:** Publicly accessible pages may remain discoverable even when they are not included in website navigation.

### Step 4: Examine the Annual Report

Download the annual report provided in the investigation and inspect its metadata using ExifTool.

```bash
exiftool annual-report.pdf
```

Pay attention to the Author field and other relevant document properties.

**Learning outcome:** File metadata can expose usernames and other information useful for further investigation.

### Step 5: Correlate the Findings

Compare the username discovered in the document metadata with the information available on the unlinked page and the staff profile.

**Learning outcome:** Combining multiple public sources can help connect an online username with a person's publicly available identity.

## 5. Tools and Techniques Used

| Tool / Technique        | Purpose                                                          |
|-------------------------|------------------------------------------------------------------|
| OSINT                   | Collecting and analyzing publicly available information.         |
| Website Investigation   | Examining public pages and organizational information.           |
| robots.txt              | Understanding crawler instructions and identifying listed paths. |
| URL Enumeration         | Exploring known website paths.                                   |
| ExifTool                | Extracting metadata from documents.                              |
| Information Correlation | Connecting clues collected from multiple sources.                |

## 6. Key Takeaways

- OSINT involves collecting and analyzing publicly available information.
- Public staff pages can reveal employee details and organizational email patterns.
- Robots.txt provides crawler instructions but does not restrict access.
- Unlinked web pages can still be publicly accessible.
- Document metadata may expose usernames, author names, and software details.
- ExifTool helps investigators examine file metadata.
- Correlating information from multiple sources can reveal connections that are not obvious individually.
- Organizations should review their public information and remove unnecessary metadata before publishing documents.

## 7. Conclusion

This room provided practical experience with basic OSINT techniques through an investigation of the Wareville Gazette website.

It demonstrated how publicly available staff information, crawler instructions, unlinked web pages, and document metadata can be combined to discover useful information about individuals and organizations.

These techniques are valuable for penetration testing reconnaissance, security assessments, and defensive exposure management.

**Main Lesson:** Information does not need to be private to be valuable to an attacker. Small public clues can be combined to build a detailed picture of an individual or organization, making OSINT awareness an important part of cybersecurity.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Open House – David Ackerman