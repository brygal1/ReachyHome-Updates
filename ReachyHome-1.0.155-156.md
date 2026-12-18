# Reachy Home 1.0.155

Remove GPT-Live peak limiting while retaining quiet speech gain (#333)

Remove per-window peak attenuation and lookahead. Preserve RMS gain for quiet speech and use the full signed PCM range without integer wraparound.
