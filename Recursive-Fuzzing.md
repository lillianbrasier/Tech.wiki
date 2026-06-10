Recursive fuzzing is an automated way to delve into the depths of a web application's directory structure. It's a pretty basic 3 step process:

1. Initial Fuzzing:
    * The fuzzing process begins with the top-level directory, typically the web root (/).
    * The fuzzer starts sending requests based on the provided wordlist containing the potential directory and file names.
    * The fuzzer analyzes server responses, looking for successful results (e.g., HTTP 200 OK) that indicate the existence of a directory.

2. Directory Discovery and Expansion:
    * When a valid directory is found, the fuzzer doesn't just note it down. It creates a new branch for that directory, essentially appending the directory name to the base URL.
    * For example, if the fuzzer finds a directory named admin at the root level, it will create a new branch like http://localhost/admin/.
    * This new branch becomes the starting point for a fresh fuzzing process. The fuzzer will again iterate through the wordlist, appending each entry to the new branch's URL (e.g., http://localhost/admin/FUZZ).

3. Iterative Depth:
    * The process repeats for each discovered directory, creating further branches and expanding the fuzzing scope deeper into the web application's structure.
    * This continues until a specified depth limit is reached (e.g., a maximum of three levels deep) or no more valid directories are found.