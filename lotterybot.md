Optional - Build a Bot to Update Predictions
import openai
openai.api_key = "..."

prompt = f"""Extract latest lottery draw info (name, region, numbers, date) from this content:

{content}
"""

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": prompt}]
)

structured = response['choices'][0]['message']['content']
