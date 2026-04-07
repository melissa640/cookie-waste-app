import { useState } from "react";

export default function App() {
  const [form, setForm] = useState({
    date: "",
    shift: "",
    cookie: "",
    type: "",
    qty: "",
    employee: ""
  });

  const [status, setStatus] = useState("");

  const addEntry = async () => {
    if (!form.date || !form.shift || !form.cookie || !form.type || !form.qty) {
      setStatus("Please fill all required fields");
      return;
    }

    const newEntry = {
      ...form,
      qty: Number(form.qty)
    };

    try {
      await fetch(
        "https://script.google.com/macros/s/AKfycbxrgKTLcqlojpkrORPvWkocEdEQY4s2Z3iJ8I3vjjwjq2LPfL84kHujVTbZZMmcbqM/exec",
        {
          method: "POST",
          mode: "no-cors", // required for Google Apps Script
          body: JSON.stringify(newEntry),
          headers: {
            "Content-Type": "application/json"
          }
        }
      );

      setStatus("Entry submitted ✅");

      // Reset form
      setForm({
        date: "",
        shift: "",
        cookie: "",
        type: "",
        qty: "",
        employee: ""
      });

    } catch (err) {
      console.error(err);
      setStatus("Error submitting ❌");
    }
  };

  return (
    <div style={{ padding: 20, fontFamily: "Arial" }}>
      <h2>Log Cookie Waste</h2>

      <input
        type="date"
        value={form.date}
        onChange={(e) => setForm({ ...form, date: e.target.value })}
      />
      <br /><br />

      <select
        value={form.shift}
        onChange={(e) => setForm({ ...form, shift: e.target.value })}
      >
        <option value="">Select Shift</option>
        <option value="morning">Morning</option>
        <option value="midday">Midday</option>
        <option value="evening">Evening</option>
      </select>
      <br /><br />

      <input
        placeholder="Employee"
        value={form.employee}
        onChange={(e) => setForm({ ...form, employee: e.target.value })}
      />
      <br /><br />

      <input
        placeholder="Cookie Name"
        value={form.cookie}
        onChange={(e) => setForm({ ...form, cookie: e.target.value })}
      />
      <br /><br />

      <select
        value={form.type}
        onChange={(e) => setForm({ ...form, type: e.target.value })}
      >
        <option value="">Waste Type</option>
        <option value="overproduction">Overproduction</option>
        <option value="quality">Quality Reject</option>
        <option value="damage">Damage</option>
        <option value="stale">Stale</option>
        <option value="training">Training/Test</option>
      </select>
      <br /><br />

      <input
        type="number"
        placeholder="Quantity"
        value={form.qty}
        onChange={(e) => setForm({ ...form, qty: e.target.value })}
      />
      <br /><br />

      <button onClick={addEntry}>Add Entry</button>

      <p style={{ marginTop: 20 }}>{status}</p>
    </div>
  );
}
