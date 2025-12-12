# HTML
HTML
from html.parser import HTMLParser
from urllib.request import urlopen
import ssl

class CountH1(HTMLParser):
    def __init__(self):
        super().__init__()
        self.h1_count = 0 

    def handle_starttag(self, tag, attrs):
        if tag == 'h1':  
            self.h1_count += 1

def testParser(url):
    ctx = ssl.create_default_context()
    ctx.check_hostname = False
    ctx.verify_mode = ssl.CERT_NONE

    content = urlopen(url, context=ctx).read().decode()
    parser = CountH1()  
    parser.feed(content)

    print(f"Number of h1 tags: {parser.h1_count}")

testParser('https://facweb.cdm.depaul.edu/asettle/web/test.html')

from html.parser import HTMLParser
from urllib.request import urlopen
import ssl

class ImgValues(HTMLParser):
    def handle_starttag(self, tag, attrs):
        if tag == 'img':
            for attr_name, attr_value in attrs:
                if attr_name == 'src':
                    print(attr_value)

def testParser(url):
    ctx = ssl.create_default_context()
    ctx.check_hostname = False
    ctx.verify_mode = ssl.CERT_NONE

    content = urlopen(url, context=ctx).read().decode()
    parser = ImgValues()
    parser.feed(content)

testParser('https://facweb.cdm.depaul.edu/asettle/web/thekids.html')
import re

text = "HELLOWorld"
lowercase_letters = re.findall(r'[a-z]', text)
print(lowercase_letters)
