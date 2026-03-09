# ban3110-homework-6

# BAN 3110 – Week 6 Homework (RapidAPI + Python)

This assignment demonstrates how to use the **RapidAPI marketplace** to access an API and retrieve data using Python in **Google Colab**.

## Overview

RapidAPI is a platform where developers publish APIs that allow applications to request data from external services. In this assignment, I explored the RapidAPI website, selected a free API, and tested it using Python.

## API Used

Movie Database Alternative API (via RapidAPI)

This API allows users to search for movie information and retrieve details such as:

* Title
* Actors
* Director
* Plot
* Ratings
* Release date

## Implementation

The API request was executed in **Google Colab** using the Python `requests` library.

Steps performed in the notebook:

1. Import required libraries (`requests`, `pprint`)
2. Define the API endpoint URL
3. Add query parameters to search for a movie
4. Include RapidAPI authentication headers
5. Send the request using `requests.get()`
6. Print the returned JSON data in a readable format

## Files Included

* `BAN3110_Week_6_Module_6_HW6_Omy_Ortiz.ipynb` – Google Colab notebook with the API request
* Video recording explaining:

  * What RapidAPI is
  * How the marketplace works
  * Demonstration of the API running in Colab

## Notes

The API key has been removed from the notebook for security purposes.
