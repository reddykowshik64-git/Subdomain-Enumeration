import requests
import threading

# Target domain
domain = "youtube.com"
# Wordlist of possible subdomains
subdomains = ["www", "mail", "blog", "admin", "dev"]

# File to store results
output_file = "valid_subdomains.txt"
lock = threading.Lock()

def check_subdomain(subdomain):
    url = f"http://{subdomain}.{domain}"
    try:
        response = requests.get(url, timeout=3)
        if response.status_code < 400:
            with lock:
                print(f"[+] Found: {url}")
                with open(output_file, "a") as f:
                    f.write(url + "\n")
    except requests.RequestException:
        pass

# Create and start threads
threads = []
for sub in subdomains:
    t = threading.Thread(target=check_subdomain, args=(sub,))
    threads.append(t)
    t.start()

# Wait for all threads to complete
for t in threads:
    t.join()

print("Enumeration completed. Results saved in", output_file)
