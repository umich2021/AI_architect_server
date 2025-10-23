from flask import Flask, request, jsonify
import os
import anthropic
import atexit
import socket
import signal
import sys
import subprocess
from system_prompt import get_sys_prompt

##kills the old port, hopefuly it's a QOL improvement
def kill_port(port):
    try:
        # Find process using the port
        result = subprocess.run(
            ['lsof', '-ti', f':{port}'],
            capture_output=True,
            text=True
        )
        if result.stdout:
            pid = int(result.stdout.strip())
            os.kill(pid, signal.SIGKILL)
            print(f"Killed process {pid} on port {port}")
    except:
        pass  # Port wasn't in use

# Kill any process on port 5001 before starting
kill_port(5001)
# intializations
app = Flask(__name__)

# Initialize Anthropic client
client = anthropic.Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

# Hardcoded system prompt
SYSTEM_PROMPT = get_sys_prompt()

# Store the last processed text globally
last_bim_text = None

@app.route("/api/v1/process-bim", methods=["POST"])
def process_bim():
    global last_bim_text

    if request.is_json:
        data = request.get_json()
        raw_text = data.get("raw_text")
    else:
        raw_text = request.form.get("raw_text")
    

    if not raw_text:
        return jsonify({"error": "raw_text is required"}), 400

    # Store raw_text for later retrieval
    last_bim_text = raw_text

    try:
        # Send prompt and text to Claude
        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=2000,
            system=SYSTEM_PROMPT,
            messages=[
                {"role": "user", "content": raw_text}
            ]
        )

        claude_reply = response.content[0].text if response.content else ""
        print("----------------------------------")
        print("------COMMITTING NEW REQUEST------")
        print("----------------------------------")
        print("----------------------------------")
        print("------Server response is------")
        print(claude_reply)
        print('------Last bim text is------')
        print(last_bim_text)
        return jsonify({
            "status": "success",
            "claude_response": claude_reply,
            "stored_raw_text": last_bim_text
        }), 200

    except Exception as e:
        return jsonify({"error": str(e)}), 500


@app.route("/api/v1/last-bim-text", methods=["GET"])
def get_last_bim_text():
    if last_bim_text:
        return jsonify({"last_bim_text": last_bim_text}), 200
    else:
        return jsonify({"message": "No BIM text stored yet"}), 404


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5001, debug=True)
