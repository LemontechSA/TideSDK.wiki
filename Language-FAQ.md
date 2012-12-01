***
# Ruby Questions
**Q: The ruby function doesn't get call at intervals.**  
R: <tt>$stdout.flush</tt> is required after puts to ensure output gets written on a timely fashion to the console.