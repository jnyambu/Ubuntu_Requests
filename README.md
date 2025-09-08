import requests
import os
from urllib.parse import urlparse
import uuid

def main():
    print("🌍 Welcome to the Ubuntu Image Fetcher")
    print("A tool for mindfully collecting images from the web\n")

    # Prompt user for URL
    url = input("Please enter the image URL: ").strip()
    
    # Create directory if not exists
    save_dir = "Fetched_Images"
    os.makedirs(save_dir, exist_ok=True)

    try:
        # Fetch the image
        response = requests.get(url, timeout=10)
        response.raise_for_status()  # Raise error for HTTP codes 4xx/5xx

        # Extract filename from URL
        parsed_url = urlparse(url)
        filename = os.path.basename(parsed_url.path)

        # If no filename, generate one
        if not filename:
            filename = f"image_{uuid.uuid4().hex}.jpg"

        save_path = os.path.join(save_dir, filename)

        # Save image in binary mode
        with open(save_path, "wb") as f:
            f.write(response.content)

        print(f"✓ Successfully fetched: {filename}")
        print(f"✓ Image saved to {save_path}")
        print("\nConnection strengthened. Community enriched.")

    except requests.exceptions.MissingSchema:
        print("⚠️ Error: The provided URL is invalid. Please include http:// or https://")
    except requests.exceptions.HTTPError as e:
        print(f"⚠️ HTTP Error: {e}")
    except requests.exceptions.ConnectionError:
        print("⚠️ Connection Error: Unable to reach the server.")
    except requests.exceptions.Timeout:
        print("⚠️ Timeout Error: The server took too long to respond.")
    except Exception as e:
        print(f"⚠️ An unexpected error occurred: {e}")

if __name__ == "__main__":
    main()
