# Emporis Payroll

A lightweight web-based payroll system built for a small office in Chennai. It replaces a manual monthly Excel payroll process with a simple web app: payroll data is imported from an Excel sheet, shown in an easy-to-read form, and turned into printable payslips.

The app is built around three masters: **Employee**, **Salary** and **Bank**. These are stored in Google Sheets, which acts as a free, zero-setup backend. Each month's payroll keeps the familiar Actual / Earned layout per employee, so existing users do not need to learn a new format. Payslips follow a clean design created in Figma, and the interface is built to be fast and simple on any device.

## Features
- Excel import of monthly payroll data
- Employee, Salary and Bank masters
- Monthly payroll view with Actual and Earned values
- Printable payslip layout
- Google Sheets as the backend database

## Tech
HTML, CSS, JavaScript, Google Sheets (Apps Script)

## Why this project
Small offices often run payroll on spreadsheets that are error-prone and hard to share. This project shows how a simple web front end plus Google Sheets can give them a more reliable payroll workflow without paying for heavy software.

## Status
Work in progress. Attendance and leave calculation and login security are being improved.
