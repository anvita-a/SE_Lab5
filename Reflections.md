# SE_Lab5

### 1. Which issues were the easiest to fix, and which were the hardest? Why?

The easiest issues to fix were old-style string formatting and adding proper logging because they mostly involved replacing % or print statements with f-strings and logging.info(). The hardest were input validation and mutable default arguments since they required understanding potential side effects and ensuring function behavior remained correct.

---

### 2. Did the static analysis tools report any false positives? If so, describe one example.

The tools were mostly accurate. A minor false positive was W1203 “Use lazy % formatting in logging functions”, which was flagged for some f-strings, even though using f-strings is acceptable and clearer for logging.

---

### 3. How would you integrate static analysis tools into your actual software development workflow?

Static analysis tools can be integrated into CI/CD pipelines to check code automatically on every commit or pull request. They can also be run locally as pre-commit hooks to catch style, bug, or security issues before code is pushed.

---

### 4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?

After applying the fixes, the code became more readable and maintainable. Logging replaced prints for better debugging, input validation prevents crashes, mutable default arguments were fixed, and unsafe eval usage was removed. Overall, the code is more robust, secure, and easier to understand.

---

### Conclusion

Ah! Got it. Here’s a conclusion specifically reflecting **your fixes and improvements**:

---

### Conclusion

Applying the six key fixes significantly improved the code quality and maintainability.
Issues like mutable default arguments, unsafe `eval()`, and missing logging were resolved.
Using f-strings throughout enhanced readability and reduced formatting warnings.
Input validation ensured functions now handle incorrect data safely, preventing runtime errors.
Safe file handling and structured logging increased robustness and traceability.
Overall, these targeted changes improved the static analysis scores and made the code cleaner, safer, and more professional.

---