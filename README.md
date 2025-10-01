# newloans2<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Loans & Insurance</title>
<style>
  body {
    background: #f8fafc;
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    color: #205081;
  }
  .main-title {
    text-align: center;
    font-size: 1.4em;
    font-weight: 650;
    margin-top: 25px;
    color: #275db2;
  }
  .display-bar {
    margin: 25px auto 24px auto;
    width: 84%;
    text-align: center;
    border: 2px solid #51baf6;
    border-radius: 7px;
    background: #f6fdfe;
    padding: 17px 0;
    color: #295176;
    font-size: 1.13em;
    font-weight: 500;
  }
  .sections-container {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    gap: 38px;
    width: 90%;
    margin: 22px auto 0 auto;
    padding-bottom: 32px;
    flex-wrap: wrap;
  }
  .section-box {
    background: #fcfdff;
    border: 2px solid #6eb7e7;
    border-radius: 11px;
    min-width: 310px;
    max-width: 350px;
    padding: 29px 18px 18px 24px;
    box-shadow: 0 2px 14px #daeefd60;
    cursor: pointer;
  }
  .section-title {
    background: #479ede;
    color: #fff;
    font-size: 1.25em;
    font-weight: 600;
    padding: 15px 0;
    border-radius: 8px;
    text-align: center;
    margin-bottom: 18px;
  }
  ul {
    margin: 0 0 8px 23px;
    padding: 0;
    font-size: 1.05em;
    color: #273965;
  }
  ul li {
    padding: 2px 0;
  }
  button.back-button {
    margin: 25px auto 20px auto;
    background-color: white;
    color: #0288d1;
    border: 3px solid #03a9f4;
    cursor: pointer;
    font-size: 18px;
    border-radius: 12px;
    font-weight: bold;
    padding: 12px 50px;
    box-shadow: 2px 2px 8px rgba(3,169,244,0.3);
    display: block;
    width: 220px;
    text-align: center;
    transition: background-color 0.3s ease, color 0.3s ease;
  }
  button.back-button:hover {
    background-color: #03a9f4;
    color: white;
    box-shadow: 2px 2px 12px rgba(3,169,244,0.7);
  }
  form.contact-form {
    max-width: 400px;
    margin: 0 auto 30px;
    padding: 20px;
    background-color: #eef7ff;
    border-radius: 10px;
    border: 1px solid #85bbeb;
  }
  form.contact-form label {
    display: block;
    margin-bottom: 8px;
    font-weight: 600;
    color: #205081;
  }
  form.contact-form input, form.contact-form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 16px;
    border: 2px solid #85bbeb;
    border-radius: 6px;
    font-size: 16px;
    box-sizing: border-box;
    resize: vertical;
  }
  form.contact-form input:focus, form.contact-form textarea:focus {
    border-color: #3a8ddb;
    outline: none;
  }
  button.submit-btn {
    width: 100%;
    background-color: #286ca8;
    color: white;
    border: none;
    padding: 14px;
    font-size: 1.1em;
    font-weight: 700;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.3s ease;
  }
  button.submit-btn:hover {
    background-color: #1f4a6b;
  }
</style>
<script>
  let currentSection = '';

  function showSection(id) {
    document.getElementById('dashboard').style.display = 'none';
    document.getElementById('loansSection').style.display = 'none';
    document.getElementById('insuranceSection').style.display = 'none';
    document.getElementById('contactFormSection').style.display = 'none';

    document.getElementById(id).style.display = 'block';
    currentSection = id;
    window.scrollTo(0,0);
  }

  function backToDashboard() {
    document.getElementById('dashboard').style.display = 'flex';
    document.getElementById('loansSection').style.display = 'none';
    document.getElementById('insuranceSection').style.display = 'none';
    document.getElementById('contactFormSection').style.display = 'none';
    currentSection = '';
    window.scrollTo(0,0);
  }

  function openContactForm(serviceName) {
    document.getElementById('loansSection').style.display = 'none';
    document.getElementById('insuranceSection').style.display = 'none';
    document.getElementById('contactFormSection').style.display = 'block';

    document.getElementById('formTitle').textContent = `Contact for ${serviceName}`;
    document.getElementById('serviceNameInput').value = serviceName;

    window.scrollTo(0,0);
  }

  function handleSubmit(event) {
    event.preventDefault();
    const form = event.target;
    const name = form.name.value.trim();
    const email = form.email.value.trim();
    const phone = form.phone.value.trim();
    const message = form.message.value.trim();
    const service = form.service.value;

    if(!name || !email || !phone || !message) {
      alert('Please fill all fields.');
      return;
    }

    const phoneNumber = '8977143043';
    const waMsg = `Name:${encodeURIComponent(name)}%0AEmail:${encodeURIComponent(email)}%0APhone:${encodeURIComponent(phone)}%0AService:${encodeURIComponent(service)}%0AMessage:${encodeURIComponent(message)}`;
    const waURL = `https://wa.me/${phoneNumber}?text=${waMsg}`;
    window.open(waURL, '_blank');
    form.reset();
    backToDashboard();
  }
</script>
</head>
<body>
  <div class="main-title">Loans & Insurance</div>
  <div class="display-bar">Add Display</div>

  <div id="dashboard" class="sections-container" style="display:flex;">
    <div class="section-box" onclick="showSection('loansSection')">
      <div class="section-title">Loans</div>
      <ul>
        <li>Loan</li>
        <li>Car</li>
        <li>Bike</li>
        <li>House</li>
        <li>Personal</li>
        <li>Business</li>
        <li>etc</li>
      </ul>
    </div>
    <div class="section-box" onclick="showSection('insuranceSection')">
      <div class="section-title">Insurance</div>
      <p style="margin-left:8px;">Location based Services</p>
      <ul>
        <li>Health</li>
        <li>Mobile</li>
        <li>Car</li>
        <li>Bike</li>
        <li>etc</li>
      </ul>
    </div>
  </div>

  <div id="loansSection" class="section-box" style="display:none; margin: 20px auto; max-width: 440px;">
    <div class="section-title">Loans Services</div>
    <ul style="text-align:left;">
      <li onclick="openContactForm('Loan')">Loan</li>
      <li onclick="openContactForm('Car Loan')">Car</li>
      <li onclick="openContactForm('Bike Loan')">Bike</li>
      <li onclick="openContactForm('House Loan')">House</li>
      <li onclick="openContactForm('Personal Loan')">Personal</li>
      <li onclick="openContactForm('Business Loan')">Business</li>
    </ul>
    <button class="back-button" onclick="backToDashboard()">Back to Dashboard</button>
  </div>

  <div id="insuranceSection" class="section-box" style="display:none; margin: 20px auto; max-width: 440px;">
    <div class="section-title">Insurance Services</div>
    <ul style="text-align:left;">
      <li onclick="openContactForm('Health Insurance')">Health</li>
      <li onclick="openContactForm('Mobile Insurance')">Mobile</li>
      <li onclick="openContactForm('Car Insurance')">Car</li>
      <li onclick="openContactForm('Bike Insurance')">Bike</li>
    </ul>
    <button class="back-button" onclick="backToDashboard()">Back to Dashboard</button>
  </div>

  <div id="contactFormSection" class="section-box" style="display:none; margin: 20px auto; max-width: 440px;">
    <h2 id="formTitle" style="text-align:center; margin-bottom: 20px;"></h2>
    <form onsubmit="handleSubmit(event)" class="contact-form">
      <input type="hidden" name="service" id="serviceNameInput" />
      <label for="name">Name:</label>
      <input id="name" name="name" type="text" placeholder="Your name" required />
      <label for="email">Email:</label>
      <input id="email" name="email" type="email" placeholder="Your email" required />
      <label for="phone">Phone:</label>
      <input id="phone" name="phone" type="tel" placeholder="Your phone number" required />
      <label for="message">Message:</label>
      <textarea id="message" name="message" rows="4" placeholder="Your message or inquiry" required></textarea>
      <button type="submit">Send via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToDashboard()">Back to Dashboard</button>
  </div>
</body>
</html>
