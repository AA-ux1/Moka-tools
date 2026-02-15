import requests

def check_site(url):
    try:
        response = requests.get(url, timeout=5)
        if response.status_code == 200:
            print(f"[+] {url} is UP!")
        else:
            print(f"[-] {url} returned error: {response.status_code}")
    except:
        print(f"[!] {url} is DOWN or invalid!")

# Start
target = input("Enter Website URL: ")
check_site(target)
https://github.com/AA-ux1/Moka-tools.gitMoka Tool, a tool for understanding the lawHacking method via MaluwarEthical hacking tools help in identifying the most popular toolsMoka Tool, a tool for understanding the law
yui
    no
    nd
    
