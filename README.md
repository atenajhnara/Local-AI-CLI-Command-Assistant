# ⚡ AI CLI Command Generator | تولید هوشمند دستورات ترمینال

A lightweight offline AI-powered CLI tool that generates safe Linux and Windows command-line instructions from natural language.  
This project runs fully locally, without OpenAI or internet access, and is optimized to be fast and low-resource.

ابزار هوشمند و سبک برای تولید دستورات ترمینال لینوکس و ویندوز با استفاده از هوش مصنوعی آفلاین.  
این پروژه بدون اینترنت و بدون فشار به سیستم اجرا می‌شود و برای استفاده روزمره و حرفه‌ای مناسب است.

---

## 🧠 Technologies Used | تکنولوژی‌های استفاده‌شده

- Python 3.10+  
- llama-cpp-python (Local LLM Inference)  
- Lightweight Quantized LLM (TinyLlama – GGUF)  
- Prompt Engineering  
- Cross-platform CLI (Linux & Windows)

---

## ⚙️ How It Works | نحوه کار

1. User describes a task in natural language.  
2. The input is injected into a controlled system prompt.  
3. A local lightweight language model processes the request.  
4. The model generates safe command-line instructions only.  
5. Commands are displayed separately for Linux and Windows.

مراحل اجرا:  
1. کاربر یک درخواست متنی وارد می‌کند  
2. درخواست داخل یک پرامپت کنترل‌شده قرار می‌گیرد  
3. مدل هوش مصنوعی آفلاین پردازش را انجام می‌دهد  
4. فقط دستورات امن ترمینال تولید می‌شود  
5. خروجی به‌صورت جداگانه برای لینوکس و ویندوز نمایش داده می‌شود  

---

## 🧩 Key Logic (Simplified) | بخش کلیدی منطق پروژه

> ⚠️ Note: The following snippet is a conceptual representation of the logic.  
> Core implementation details are intentionally abstracted.

```python
# Load local language model
llm = LocalLLM(model_path="models/lightweight.gguf")

# Inject system rules
prompt = build_prompt(user_input)

# Generate safe CLI commands
response = llm.generate(prompt)

# Display platform-specific commands
print_linux_commands(response)
print_windows_commands(response)