<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rahul Kumar — Creative Portfolio</title>
    <style>
        :root {
            --bg-primary: #0a0a0f;
            --bg-secondary: #12121a;
            --bg-card: #181825;
            --bg-card-hover: #1e1e2e;
            --text-primary: #e8e6f0;
            --text-secondary: #a09cb8;
            --text-muted: #6b6780;
            --accent: #c7485c;
            --accent-soft: #e8607a;
            --accent-glow: rgba(199, 72, 92, 0.25);
            --gold: #c9a050;
            --gold-soft: #d4b368;
            --border: #262636;
            --border-light: #2e2e42;
            --radius-sm: 10px;
            --radius-md: 16px;
            --radius-lg: 22px;
            --radius-xl: 28px;
            --shadow-card: 0 4px 24px rgba(0, 0, 0, 0.4);
            --shadow-elevated: 0 12px 48px rgba(0, 0, 0, 0.55);
            --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            min-height: 100vh;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            background-image:
                radial-gradient(ellipse at 30% 10%, rgba(199, 72, 92, 0.06) 0%, transparent 60%),
                radial-gradient(ellipse at 70% 80%, rgba(201, 160, 80, 0.04) 0%, transparent 60%),
                radial-gradient(ellipse at 50% 50%, rgba(120, 100, 180, 0.03) 0%, transparent 70%);
            background-attachment: fixed;
        }

        /* ── Navigation ───────────────────── */
        .nav {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            background: rgba(10, 10, 15, 0.75);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border);
            transition: var(--transition);
        }

        .nav.scrolled {
            background: rgba(10, 10, 15, 0.92);
            border-bottom-color: var(--border-light);
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.35);
        }

        .nav-inner {
            max-width: 1200px;
            margin: 0 auto;
            padding: 16px 28px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 20px;
        }

        .nav-brand {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
            font-size: 1.2rem;
            color: var(--text-primary);
            text-decoration: none;
            letter-spacing: -0.3px;
        }

        .nav-brand .brand-icon {
            width: 38px;
            height: 38px;
            border-radius: var(--radius-sm);
            background: linear-gradient(135deg, var(--accent), #a03b4e);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            color: #fff;
            box-shadow: 0 4px 14px var(--accent-glow);
        }

        .nav-links {
            display: flex;
            gap: 8px;
            list-style: none;
            flex-wrap: wrap;
            justify-content: flex-end;
        }

        .nav-links a {
            color: var(--text-secondary);
            text-decoration: none;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 500;
            transition: var(--transition);
            white-space: nowrap;
        }

        .nav-links a:hover,
        .nav-links a.active {
            color: var(--text-primary);
            background: rgba(255, 255, 255, 0.04);
        }

        .nav-links a.cta-nav {
            background: var(--accent);
            color: #fff;
            font-weight: 600;
            padding: 8px 20px;
            border-radius: 22px;
            box-shadow: 0 4px 16px var(--accent-glow);
        }
        .nav-links a.cta-nav:hover {
            background: var(--accent-soft);
            box-shadow: 0 6px 22px rgba(199, 72, 92, 0.4);
        }

        /* ── Layout ──────────────────────── */
        .container {
            max-width: 1060px;
            margin: 0 auto;
            padding: 100px 24px 60px;
        }

        /* ── Hero / Profile Header ───────── */
        .profile-header {
            display: flex;
            gap: 36px;
            align-items: flex-start;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }

        .avatar-wrapper {
            flex-shrink: 0;
            position: relative;
        }

        .avatar {
            width: 150px;
            height: 150px;
            border-radius: var(--radius-lg);
            background: linear-gradient(145deg, #1c1c2e, #262640);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.8rem;
            font-weight: 700;
            color: #fff;
            position: relative;
            overflow: hidden;
            box-shadow: var(--shadow-elevated);
            border: 3px solid var(--border-light);
            transition: var(--transition);
        }

        .avatar::before {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(180deg,
                    rgba(199, 72, 92, 0.25) 0%,
                    rgba(199, 72, 92, 0.05) 50%,
                    transparent 100%);
            z-index: 1;
        }

        .avatar .avatar-text {
            position: relative;
            z-index: 2;
            letter-spacing: -2px;
            text-shadow: 0 2px 12px rgba(0, 0, 0, 0.5);
        }

        .status-badge {
            position: absolute;
            bottom: 6px;
            right: 6px;
            z-index: 3;
            background: #1a1a28;
            border: 2px solid var(--border-light);
            border-radius: 20px;
            padding: 5px 12px;
            font-size: 0.72rem;
            font-weight: 600;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            gap: 5px;
            backdrop-filter: blur(8px);
            white-space: nowrap;
            letter-spacing: 0.2px;
        }

        .status-dot {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: #f0c040;
            animation: pulse-dot 2.2s ease-in-out infinite;
            box-shadow: 0 0 8px rgba(240, 192, 64, 0.6);
        }

        @keyframes pulse-dot {
            0%,
            100% {
                opacity: 0.55;
                transform: scale(1);
            }
            50% {
                opacity: 1;
                transform: scale(1.35);
            }
        }

        .profile-info {
            flex: 1;
            min-width: 260px;
            padding-top: 6px;
        }

        .profile-name {
            font-size: 2.3rem;
            font-weight: 800;
            letter-spacing: -0.6px;
            line-height: 1.15;
            margin-bottom: 2px;
            color: #fff;
        }

        .profile-username {
            font-size: 1rem;
            color: var(--text-muted);
            margin-bottom: 10px;
            font-weight: 500;
            letter-spacing: -0.2px;
        }

        .profile-tagline {
            font-size: 1.05rem;
            color: var(--text-secondary);
            font-style: italic;
            margin-bottom: 14px;
            line-height: 1.5;
            max-width: 500px;
            letter-spacing: -0.1px;
        }

        .meta-row {
            display: flex;
            gap: 28px;
            flex-wrap: wrap;
            margin-bottom: 14px;
        }

        .meta-item {
            display: flex;
            align-items: center;
            gap: 7px;
            font-size: 0.9rem;
            color: var(--text-secondary);
        }

        .meta-item .meta-icon {
            font-size: 1.1rem;
            opacity: 0.7;
        }

        .meta-item strong {
            color: var(--text-primary);
            font-weight: 600;
        }

        .identity-badges {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-top: 8px;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 7px 15px;
            font-size: 0.82rem;
            font-weight: 500;
            color: var(--text-secondary);
            letter-spacing: 0.2px;
            transition: var(--transition);
        }

        .badge.highlight {
            background: rgba(199, 72, 92, 0.1);
            border-color: rgba(199, 72, 92, 0.3);
            color: var(--accent-soft);
            font-weight: 600;
        }
        .badge.gold {
            background: rgba(201, 160, 80, 0.08);
            border-color: rgba(201, 160, 80, 0.3);
            color: var(--gold-soft);
            font-weight: 600;
        }

        /* ── Stats Row ───────────────────── */
        .stats-row {
            display: flex;
            gap: 14px;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }

        .stat-card {
            flex: 1;
            min-width: 130px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 18px 20px;
            text-align: center;
            transition: var(--transition);
            cursor: default;
        }

        .stat-card:hover {
            background: var(--bg-card-hover);
            border-color: var(--border-light);
            box-shadow: var(--shadow-card);
            transform: translateY(-2px);
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            letter-spacing: -0.5px;
            color: #fff;
            line-height: 1;
        }

        .stat-label {
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-top: 4px;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 0.6px;
        }

        .stat-card.accent {
            border-color: rgba(199, 72, 92, 0.35);
            background: rgba(199, 72, 92, 0.06);
        }
        .stat-card.accent .stat-number {
            color: var(--accent-soft);
        }

        /* ── Dashboard Card ──────────────── */
        .dashboard-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            padding: 22px 26px;
            margin-bottom: 32px;
            display: flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
            transition: var(--transition);
            box-shadow: var(--shadow-card);
        }

        .dashboard-card:hover {
            border-color: var(--border-light);
            box-shadow: var(--shadow-elevated);
        }

        .dashboard-icon {
            width: 48px;
            height: 48px;
            border-radius: var(--radius-sm);
            background: linear-gradient(135deg, #1e3a3a, #1a2e2e);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            flex-shrink: 0;
        }

        .dashboard-info {
            flex: 1;
            min-width: 180px;
        }
        .dashboard-info .dash-title {
            font-weight: 700;
            font-size: 0.95rem;
            color: var(--text-primary);
            letter-spacing: -0.2px;
        }
        .dashboard-info .dash-subtitle {
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        .dashboard-views {
            font-weight: 800;
            font-size: 1.6rem;
            color: #fff;
            letter-spacing: -0.4px;
            white-space: nowrap;
        }
        .dashboard-views span {
            font-size: 0.8rem;
            color: var(--text-muted);
            font-weight: 500;
        }

        /* ── Section Title ───────────────── */
        .section-title {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1.6px;
            color: var(--text-muted);
            margin-bottom: 14px;
            font-weight: 700;
            padding-left: 2px;
        }

        /* ── Info Grid ───────────────────── */
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 16px;
            margin-bottom: 36px;
        }

        .info-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 18px 20px;
            display: flex;
            align-items: flex-start;
            gap: 13px;
            transition: var(--transition);
        }

        .info-card:hover {
            background: var(--bg-card-hover);
            border-color: var(--border-light);
            box-shadow: var(--shadow-card);
        }

        .info-card .info-icon {
            flex-shrink: 0;
            width: 36px;
            height: 36px;
            border-radius: var(--radius-sm);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            background: rgba(255, 255, 255, 0.03);
        }

        .info-card .info-content .info-label {
            font-size: 0.72rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.8px;
            font-weight: 600;
            margin-bottom: 2px;
        }
        .info-card .info-content .info-value {
            font-weight: 600;
            color: var(--text-primary);
            font-size: 0.95rem;
            letter-spacing: -0.2px;
        }

        /* ── Music Player Card ───────────── */
        .music-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            padding: 20px 24px;
            display: flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
            margin-bottom: 36px;
            transition: var(--transition);
            box-shadow: var(--shadow-card);
        }

        .music-card:hover {
            border-color: var(--border-light);
            box-shadow: var(--shadow-elevated);
        }

        .music-art {
            width: 54px;
            height: 54px;
            border-radius: var(--radius-sm);
            background: linear-gradient(135deg, #3a1c2e, #2e1a3a);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            flex-shrink: 0;
            animation: gentle-pulse 4s ease-in-out infinite;
        }

        @keyframes gentle-pulse {
            0%,
            100% {
                box-shadow: 0 0 0 0 rgba(199, 72, 92, 0.3);
            }
            50% {
                box-shadow: 0 0 0 14px rgba(199, 72, 92, 0);
            }
        }

        .music-info .music-label {
            font-size: 0.7rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 600;
        }
        .music-info .music-track {
            font-weight: 700;
            color: #fff;
            font-size: 1rem;
            letter-spacing: -0.3px;
        }
        .music-info .music-artist {
            color: var(--text-secondary);
            font-size: 0.85rem;
        }

        .music-eq {
            display: flex;
            gap: 3px;
            align-items: flex-end;
            height: 28px;
            margin-left: auto;
            flex-shrink: 0;
        }
        .music-eq .bar {
            width: 4px;
            border-radius: 2px;
            background: var(--accent);
            animation: eq 1.2s ease-in-out infinite;
        }
        .music-eq .bar:nth-child(1) {
            height: 16px;
            animation-delay: 0s;
        }
        .music-eq .bar:nth-child(2) {
            height: 24px;
            animation-delay: 0.15s;
        }
        .music-eq .bar:nth-child(3) {
            height: 12px;
            animation-delay: 0.3s;
        }
        .music-eq .bar:nth-child(4) {
            height: 20px;
            animation-delay: 0.45s;
        }
        .music-eq .bar:nth-child(5) {
            height: 8px;
            animation-delay: 0.6s;
        }

        @keyframes eq {
            0%,
            100% {
                transform: scaleY(1);
            }
            50% {
                transform: scaleY(2.2);
            }
        }

        /* ── Social Links ────────────────── */
        .social-section {
            margin-bottom: 36px;
        }

        .social-links {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .social-link {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 24px;
            padding: 10px 18px;
            color: var(--text-secondary);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.88rem;
            transition: var(--transition);
            letter-spacing: -0.2px;
        }

        .social-link:hover {
            background: var(--bg-card-hover);
            border-color: var(--accent);
            color: #fff;
            box-shadow: 0 4px 18px var(--accent-glow);
            transform: translateY(-2px);
        }

        .social-link .sl-icon {
            font-size: 1.2rem;
        }

        /* ── Footer ──────────────────────── */
        .footer {
            text-align: center;
            padding: 30px 24px;
            border-top: 1px solid var(--border);
            color: var(--text-muted);
            font-size: 0.8rem;
            letter-spacing: 0.3px;
            margin-top: 20px;
        }

        .footer .heart {
            color: var(--accent);
            display: inline-block;
            animation: heartbeat 1.4s ease-in-out infinite;
        }

        @keyframes heartbeat {
            0%,
            100% {
                transform: scale(1);
            }
            15% {
                transform: scale(1.25);
            }
            30% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.2);
            }
            70% {
                transform: scale(1);
            }
        }

        /* ── Responsive ──────────────────── */
        @media (max-width: 768px) {
            .container {
                padding: 88px 16px 40px;
            }
            .profile-header {
                gap: 22px;
                flex-direction: column;
                align-items: center;
                text-align: center;
            }
            .profile-info {
                text-align: center;
            }
            .profile-tagline {
                max-width: 100%;
            }
            .meta-row {
                justify-content: cent<img width="1070" height="4096" alt="1000139115" src="https://github.com/user-attachments/assets/707097ab-ac32-4b62-863d-ff7a25f8e545" />
