# Lab 10: Knowledge check

**Take the screenshot for question 1, and answer question 2 below it, in your own words, in one to three sentences.** Replace the `...` below **Your answer:** with your text.

## 1. From the URL to the function

A classmate calls `${API}books/pg74.txt` and gets an error. To help, you need to know which Lambda function answered the request. In the **AWS Console**, open **API Gateway** → **APIs** → `book-analyzer` → **Resources**, click the `GET` method under `/books/{key}`, and look at its **Integration request**: the setting that tells API Gateway where to pass the request.

Take a screenshot that shows the integration request and the Lambda function it names, and save it as `results/api-gateway.png`.

## 2. Which Lambda function answers the request?

Name the Lambda function from your screenshot. Why did Chalice create this function instead of using `book-analyzer-dev-analyze_new_book` from Lab 07?

**Your answer:**

The Lambda function that answers a request to /books/pg74.txt is book-analyzer-dev. Chalice created that function for the API because every @app.route handler runs in one Lambda, named with the app and the stage, and API Gateway invokes it when someone calls the URL. It did not reuse book-analyzer-dev-analyze_new_book, because that function is the Lab 07 S3 handler: it runs only when a .txt file is uploaded and calls analyze_book, so it is not the handler for HTTP requests.