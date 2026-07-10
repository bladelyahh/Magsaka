<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magsaka - Fresh Farm Products Marketplace</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: #f5f5f5;
            color: #212121;
        }

        /* Header Navigation */
        header {
            background: linear-gradient(135deg, #16a34a 0%, #22c55e 100%);
            padding: 0.8rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
        }

        .header-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1.5rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 800;
            color: white;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            white-space: nowrap;
            letter-spacing: -0.5px;
        }

        .search-box {
            flex: 1;
            max-width: 500px;
            position: relative;
        }

        .search-box input {
            width: 100%;
            padding: 0.7rem 1.5rem 0.7rem 2.8rem;
            border: none;
            border-radius: 24px;
            font-size: 0.95rem;
            background: white;
            transition: all 0.3s;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }

        .search-box input::placeholder {
            color: #999;
        }

        .search-box input:focus {
            outline: none;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
        }

        .search-icon {
            position: absolute;
            left: 1rem;
            top: 50%;
            transform: translateY(-50%);
            color: #999;
            font-size: 1.1rem;
            pointer-events: none;
        }

        .header-actions {
            display: flex;
            gap: 0.75rem;
            align-items: center;
        }

        .nav-btn {
            background: rgba(255, 255, 255, 0.15);
            color: white;
            border: none;
            padding: 0.65rem 1.2rem;
            border-radius: 22px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 0.4rem;
            white-space: nowrap;
            backdrop-filter: blur(10px);
        }

        .nav-btn:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: translateY(-2px);
        }

        .nav-btn.active {
            background: #fbbf24;
            color: #1f2937;
            font-weight: 600;
            box-shadow: 0 4px 12px rgba(251, 191, 36, 0.3);
        }

        .badge {
            background: #ef4444;
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.75rem;
            font-weight: bold;
            margin-left: -0.5rem;
        }

        /* Hero Banner */
        .hero {
            background: linear-gradient(135deg, rgba(22, 163, 74, 0.95), rgba(132, 204, 22, 0.95)), url('https://images.unsplash.com/photo-1488459716781-6f3ee1e28e54?w=1400&fit=crop');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 5rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(22, 163, 74, 0.85), rgba(34, 197, 94, 0.85));
            z-index: 1;
        }

        .hero-content {
            position: relative;
            z-index: 2;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            font-weight: 800;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.2);
            letter-spacing: -1px;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            opacity: 0.95;
        }

        .hero-btn {
            background: #fbbf24;
            color: #1f2937;
            padding: 1.1rem 3rem;
            border: none;
            border-radius: 28px;
            font-size: 1.1rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 6px 20px rgba(251, 191, 36, 0.3);
        }

        .hero-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 28px rgba(251, 191, 36, 0.4);
        }

        .hero-btn:active {
            transform: translateY(-1px);
        }

        /* Main Container */
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 2.5rem 1rem;
        }

        /* Promo Section */
        .promo-section {
            background: linear-gradient(135deg, #fbbf24, #fcd34d);
            border-radius: 20px;
            padding: 3rem;
            margin-bottom: 3.5rem;
            text-align: center;
            box-shadow: 0 12px 32px rgba(251, 191, 36, 0.25);
            color: #1f2937;
            position: relative;
            overflow: hidden;
        }

        .promo-section::before {
            content: '🎉';
            position: absolute;
            font-size: 4rem;
            opacity: 0.1;
            right: -20px;
            top: -20px;
        }

        .promo-section h2 {
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 0.75rem;
        }

        .promo-section p {
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
            opacity: 0.9;
        }

        /* Section Title */
        .section-title {
            font-size: 2rem;
            font-weight: 800;
            color: #16a34a;
            margin-bottom: 2rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
            letter-spacing: -0.5px;
        }

        /* Category Filter */
        .category-section {
            margin-bottom: 3.5rem;
        }

        .category-scroll {
            display: flex;
            gap: 1rem;
            overflow-x: auto;
            padding-bottom: 1rem;
            margin-bottom: 1.5rem;
            scroll-behavior: smooth;
        }

        .category-scroll::-webkit-scrollbar {
            height: 6px;
        }

        .category-scroll::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 10px;
        }

        .category-scroll::-webkit-scrollbar-thumb {
            background: #84cc16;
            border-radius: 10px;
        }

        .category-btn {
            background: white;
            border: 2px solid #e5e7eb;
            padding: 0.9rem 2rem;
            border-radius: 28px;
            cursor: pointer;
            font-weight: 600;
            white-space: nowrap;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            flex-shrink: 0;
            font-size: 0.95rem;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
        }

        .category-btn:hover {
            border-color: #84cc16;
            color: #16a34a;
            transform: translateY(-2px);
        }

        .category-btn.active {
            background: linear-gradient(135deg, #16a34a, #22c55e);
            color: white;
            border-color: transparent;
            box-shadow: 0 6px 16px rgba(22, 163, 74, 0.2);
        }

        /* Product Grid */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 1.75rem;
            margin-bottom: 3rem;
        }

        .product-card {
            background: white;
            border-radius: 14px;
            overflow: hidden;
            box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            cursor: pointer;
            display: flex;
            flex-direction: column;
            height: 100%;
            position: relative;
        }

        .product-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 16px 40px rgba(22, 163, 74, 0.2);
        }

        .product-image-wrapper {
            position: relative;
            width: 100%;
            height: 220px;
            background: linear-gradient(135deg, #f0fdf4, #fef3c7);
            overflow: hidden;
        }

        .product-image {
            width: 100%;
            height: 100%;
            background-size: cover;
            background-position: center;
            transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .product-card:hover .product-image {
            transform: scale(1.08);
        }

        .product-badge {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: linear-gradient(135deg, #ef4444, #dc2626);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 24px;
            font-size: 0.8rem;
            font-weight: 700;
            box-shadow: 0 4px 12px rgba(239, 68, 68, 0.3);
        }

        .sold-badge {
            position: absolute;
            top: 1rem;
            left: 1rem;
            background: rgba(0, 0, 0, 0.7);
            color: white;
            padding: 0.4rem 0.8rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
        }

        .product-info {
            padding: 1.5rem;
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        .product-farmer {
            font-size: 0.8rem;
            color: #999;
            margin-bottom: 0.6rem;
            font-weight: 500;
        }

        .product-name {
            font-size: 1.05rem;
            font-weight: 700;
            color: #212121;
            margin-bottom: 0.75rem;
            line-height: 1.4;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .product-rating {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 1rem;
            font-size: 0.85rem;
        }

        .rating-stars {
            color: #fbbf24;
            font-size: 0.9rem;
        }

        .rating-count {
            color: #999;
            font-size: 0.8rem;
        }

        .product-footer {
            margin-top: auto;
            border-top: 1px solid #f0f0f0;
            padding-top: 1rem;
        }

        .product-price {
            font-size: 1.5rem;
            font-weight: 800;
            color: #16a34a;
            margin-bottom: 0.75rem;
        }

        .product-price-original {
            font-size: 0.85rem;
            color: #999;
            text-decoration: line-through;
            margin-left: 0.75rem;
        }

        .product-actions {
            display: flex;
            gap: 0.75rem;
        }

        .btn-favorite {
            flex: 0.35;
            background: #fef3c7;
            border: 2px solid #fbbf24;
            padding: 0.75rem;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1.2rem;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .btn-favorite:hover {
            background: #fbbf24;
            transform: scale(1.08);
        }

        .btn-favorite.favorited {
            background: #fbbf24;
            color: #ef4444;
        }

        .btn-buy {
            flex: 1;
            background: linear-gradient(135deg, #16a34a, #22c55e);
            color: white;
            border: none;
            padding: 0.75rem;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 700;
            font-size: 0.95rem;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 4px 12px rgba(22, 163, 74, 0.2);
        }

        .btn-buy:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(22, 163, 74, 0.3);
        }

        /* Product Detail Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.6);
            z-index: 2000;
            animation: fadeIn 0.3s;
            overflow-y: auto;
            padding: 2rem 1rem;
        }

        .modal.show {
            display: flex;
            align-items: flex-start;
            justify-content: center;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes slideUp {
            from { transform: translateY(30px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-content {
            background: white;
            border-radius: 18px;
            width: 100%;
            max-width: 1100px;
            animation: slideUp 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .product-detail-wrapper {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2.5rem;
            padding: 2.5rem;
        }

        .product-detail-images {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .main-image {
            width: 100%;
            height: 450px;
            border-radius: 14px;
            background-size: cover;
            background-position: center;
            border: 2px solid #f0f0f0;
            transition: all 0.3s;
        }

        .thumbnail-container {
            display: flex;
            gap: 0.75rem;
            overflow-x: auto;
        }

        .thumbnail {
            width: 90px;
            height: 90px;
            border-radius: 10px;
            background-size: cover;
            background-position: center;
            cursor: pointer;
            border: 3px solid #e5e7eb;
            transition: all 0.3s;
            flex-shrink: 0;
        }

        .thumbnail:hover,
        .thumbnail.active {
            border-color: #16a34a;
            transform: scale(1.05);
        }

        .product-detail-info {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .detail-header {
            border-bottom: 2px solid #f0f0f0;
            padding-bottom: 1.5rem;
        }

        .detail-header h1 {
            font-size: 2rem;
            font-weight: 800;
            color: #212121;
            margin-bottom: 1rem;
            line-height: 1.2;
        }

        .seller-info {
            display: flex;
            align-items: center;
            gap: 1.25rem;
            background: linear-gradient(135deg, #f9f9f9, #fafafa);
            padding: 1.25rem;
            border-radius: 12px;
            border: 1px solid #f0f0f0;
        }

        .seller-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, #16a34a, #84cc16);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
            font-weight: 800;
            box-shadow: 0 4px 12px rgba(22, 163, 74, 0.2);
        }

        .seller-details {
            flex: 1;
        }

        .seller-name {
            font-weight: 700;
            color: #212121;
            font-size: 1rem;
            margin-bottom: 0.4rem;
        }

        .seller-rating {
            font-size: 0.9rem;
            color: #666;
        }

        .seller-rating span {
            color: #fbbf24;
            font-weight: 700;
        }

        .price-section {
            background: linear-gradient(135deg, #f9fafb, #fafbfc);
            padding: 2rem;
            border-radius: 12px;
            border: 2px solid #f0f0f0;
        }

        .price-display {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .current-price {
            font-size: 3rem;
            font-weight: 800;
            color: #16a34a;
        }

        .original-price {
            font-size: 1.3rem;
            color: #999;
            text-decoration: line-through;
        }

        .discount-badge {
            background: linear-gradient(135deg, #ef4444, #dc2626);
            color: white;
            padding: 0.6rem 1.2rem;
            border-radius: 24px;
            font-weight: 700;
            font-size: 1rem;
            box-shadow: 0 4px 12px rgba(239, 68, 68, 0.3);
        }

        .stock-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
            font-size: 0.95rem;
        }

        .stock-status {
            font-weight: 700;
            color: #16a34a;
        }

        .stock-status.low {
            color: #ef4444;
        }

        .quantity-selector {
            display: flex;
            align-items: center;
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .qty-label {
            font-weight: 700;
            color: #212121;
            min-width: 100px;
        }

        .qty-controls {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            background: white;
            border: 2px solid #e5e7eb;
            border-radius: 10px;
            padding: 0.5rem;
        }

        .qty-btn {
            width: 40px;
            height: 40px;
            border: none;
            background: #f9f9f9;
            cursor: pointer;
            font-weight: 700;
            color: #16a34a;
            transition: all 0.3s;
            border-radius: 8px;
            font-size: 1.1rem;
        }

        .qty-btn:hover {
            background: #f0fdf4;
            color: #15803d;
        }

        .qty-display {
            width: 60px;
            text-align: center;
            font-weight: 700;
            color: #212121;
        }

        .action-buttons {
            display: flex;
            gap: 1rem;
        }

        .btn-cart {
            flex: 1;
            padding: 1.1rem;
            background: #fef3c7;
            border: 2px solid #fbbf24;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            color: #1f2937;
        }

        .btn-cart:hover {
            background: #fbbf24;
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(251, 191, 36, 0.3);
        }

        .btn-buy-now {
            flex: 1;
            padding: 1.1rem;
            background: linear-gradient(135deg, #16a34a, #22c55e);
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            color: white;
            box-shadow: 0 6px 16px rgba(22, 163, 74, 0.2);
        }

        .btn-buy-now:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 24px rgba(22, 163, 74, 0.3);
        }

        .details-tabs {
            display: flex;
            gap: 2.5rem;
            border-bottom: 2px solid #f0f0f0;
            margin-bottom: 2rem;
        }

        .detail-tab {
            padding: 1.2rem 0;
            border: none;
            background: none;
            cursor: pointer;
            font-weight: 700;
            font-size: 1rem;
            color: #999;
            transition: all 0.3s;
            border-bottom: 3px solid transparent;
            position: relative;
        }

        .detail-tab.active {
            color: #16a34a;
            border-bottom-color: #16a34a;
        }

        .detail-content {
            display: none;
        }

        .detail-content.active {
            display: block;
        }

        .specifications {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
        }

        .spec-item {
            padding-bottom: 1.25rem;
            border-bottom: 1px solid #f0f0f0;
        }

        .spec-label {
            font-weight: 700;
            color: #999;
            margin-bottom: 0.4rem;
            font-size: 0.9rem;
        }

        .spec-value {
            color: #212121;
            font-weight: 600;
            font-size: 1rem;
        }

        .reviews-container {
            display: flex;
            flex-direction: column;
            gap: 1.75rem;
        }

        .review-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            padding-bottom: 2rem;
            border-bottom: 2px solid #f0f0f0;
            margin-bottom: 2rem;
            gap: 3rem;
        }

        .overall-rating {
            text-align: center;
            min-width: 120px;
        }

        .overall-rating-number {
            font-size: 3.5rem;
            font-weight: 800;
            color: #16a34a;
        }

        .overall-rating-text {
            color: #999;
            font-size: 0.9rem;
            margin-top: 0.5rem;
        }

        .rating-bars {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .rating-bar {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .bar-label {
            width: 50px;
            font-size: 0.9rem;
            color: #999;
            text-align: right;
        }

        .bar-fill {
            flex: 1;
            height: 10px;
            background: #e5e7eb;
            border-radius: 5px;
            overflow: hidden;
        }

        .bar-progress {
            height: 100%;
            background: linear-gradient(90deg, #16a34a, #84cc16);
            border-radius: 5px;
        }

        .bar-count {
            width: 40px;
            text-align: right;
            font-size: 0.9rem;
            color: #999;
        }

        .review-item {
            padding: 1.75rem;
            border: 1px solid #f0f0f0;
            border-radius: 12px;
            background: #fafafa;
        }

        .review-header-item {
            display: flex;
            justify-content: space-between;
            align-items: start;
            margin-bottom: 1rem;
        }

        .review-user {
            font-weight: 700;
            color: #212121;
        }

        .review-date {
            font-size: 0.85rem;
            color: #999;
        }

        .review-rating {
            color: #fbbf24;
            font-size: 0.95rem;
            margin-bottom: 0.75rem;
        }

        .review-text {
            color: #666;
            line-height: 1.7;
            margin-bottom: 1rem;
        }

        .review-images {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .review-image {
            width: 100px;
            height: 100px;
            border-radius: 10px;
            background-size: cover;
            background-position: center;
            cursor: pointer;
            transition: transform 0.3s;
            border: 2px solid #e5e7eb;
        }

        .review-image:hover {
            transform: scale(1.05);
        }

        .modal-close-btn {
            position: absolute;
            top: 1.5rem;
            right: 1.5rem;
            background: white;
            border: none;
            font-size: 2rem;
            cursor: pointer;
            width: 45px;
            height: 45px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
            transition: all 0.3s;
            z-index: 10;
            color: #999;
        }

        .modal-close-btn:hover {
            background: #f5f5f5;
            color: #212121;
            transform: rotate(90deg);
        }

        /* Tab Content */
        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .empty-state {
            text-align: center;
            padding: 6rem 2rem;
        }

        .empty-state-icon {
            font-size: 5rem;
            margin-bottom: 1.5rem;
        }

        .empty-state h3 {
            font-size: 1.8rem;
            font-weight: 800;
            color: #212121;
            margin-bottom: 0.75rem;
        }

        .empty-state p {
            color: #666;
            margin-bottom: 2rem;
            font-size: 1rem;
        }

        /* Toast Notification */
        .toast {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background: white;
            padding: 1.25rem 1.75rem;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
            z-index: 3000;
            animation: slideIn 0.3s;
            display: flex;
            align-items: center;
            gap: 1rem;
            max-width: 380px;
            font-weight: 500;
        }

        .toast.success {
            border-left: 5px solid #22c55e;
        }

        .toast.error {
            border-left: 5px solid #ef4444;
        }

        .toast.info {
            border-left: 5px solid #3b82f6;
        }

        @keyframes slideIn {
            from { transform: translateX(400px); }
            to { transform: translateX(0); }
        }

        /* Footer */
        footer {
            background: linear-gradient(135deg, #1f2937 0%, #111827 100%);
            color: white;
            padding: 4rem 2rem 2rem;
            margin-top: 5rem;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-section h4 {
            color: #fbbf24;
            margin-bottom: 1.25rem;
            font-size: 1rem;
            font-weight: 800;
            letter-spacing: 0.5px;
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section ul li {
            margin-bottom: 0.75rem;
        }

        .footer-section ul li a {
            color: #d1d5db;
            text-decoration: none;
            transition: all 0.3s;
            font-size: 0.9rem;
            cursor: pointer;
            display: inline-block;
        }

        .footer-section ul li a:hover {
            color: #fbbf24;
            transform: translateX(4px);
        }

        .footer-bottom {
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            padding-top: 2rem;
            font-size: 0.9rem;
            color: #9ca3af;
            max-width: 1400px;
            margin: 0 auto;
        }

        /* Seller Registration Modal */
        .seller-form-wrapper {
            max-width: 650px;
            position: relative;
        }

        .progress-indicator {
            display: flex;
            justify-content: space-between;
            margin-bottom: 2.5rem;
            position: relative;
        }

        .progress-indicator::before {
            content: '';
            position: absolute;
            top: 20px;
            left: 5%;
            right: 5%;
            height: 3px;
            background: #e5e7eb;
            z-index: 0;
        }

        .progress-step {
            flex: 1;
            text-align: center;
            position: relative;
            z-index: 1;
        }

        .step-circle {
            width: 45px;
            height: 45px;
            margin: 0 auto 0.75rem;
            border-radius: 50%;
            background: #e5e7eb;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: #999;
            transition: all 0.3s;
        }

        .progress-step.active .step-circle {
            background: #16a34a;
            color: white;
            box-shadow: 0 4px 12px rgba(22, 163, 74, 0.3);
        }

        .progress-step.completed .step-circle {
            background: #22c55e;
            color: white;
        }

        .step-label {
            font-size: 0.85rem;
            color: #999;
            font-weight: 500;
        }

        .form-section {
            display: none;
        }

        .form-section.active {
            display: block;
            animation: slideUp 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .form-group {
            margin-bottom: 1.75rem;
        }

        .form-group label {
            display: block;
            font-weight: 700;
            margin-bottom: 0.7rem;
            color: #212121;
            font-size: 0.95rem;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.95rem;
            border: 2px solid #e5e7eb;
            border-radius: 10px;
            font-size: 0.95rem;
            transition: all 0.3s;
            font-family: inherit;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #16a34a;
            box-shadow: 0 0 0 4px rgba(22, 163, 74, 0.1);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .product-detail-wrapper {
                grid-template-columns: 1fr;
                padding: 1.5rem;
            }

            .main-image {
                height: 300px;
            }

            .detail-header h1 {
                font-size: 1.5rem;
            }

            .current-price {
                font-size: 2rem;
            }

            .specifications {
                grid-template-columns: 1fr;
            }

            .header-container {
                gap: 1rem;
            }

            .search-box {
                max-width: 100%;
            }

            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
                gap: 1rem;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .hero h1 {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
                gap: 0.75rem;
            }

            .current-price {
                font-size: 1.8rem;
            }

            .detail-header h1 {
                font-size: 1.2rem;
            }

            .thumbnail {
                width: 70px;
                height: 70px;
            }

            .action-buttons {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-container">
            <a href="#" class="logo" onclick="switchTab('shop'); return false;">🚜 Magsaka</a>
            <div class="search-box">
                <span class="search-icon">🔍</span>
                <input type="text" id="searchInput" placeholder="Search products, farmers...">
            </div>
            <div class="header-actions">
                <button class="nav-btn active" onclick="switchTab('shop')">Shop</button>
                <button class="nav-btn" onclick="switchTab('favorites')">❤️ <span id="favCount">0</span></button>
                <button class="nav-btn" onclick="switchTab('orders')">Orders</button>
                <button class="nav-btn" onclick="openModal('sellerModal')">👨‍🌾 Sell</button>
            </div>
        </div>
    </header>

    <!-- Shop Tab -->
    <div id="shopTab" class="tab-content active">
        <!-- Hero Banner -->
        <div class="hero">
            <div class="hero-content">
                <h1>🥬 Fresh From Farm to Your Table</h1>
                <p>Get the freshest produce directly from local farmers</p>
                <button class="hero-btn" onclick="document.querySelector('.category-section').scrollIntoView({behavior: 'smooth'})">
                    Start Shopping →
                </button>
            </div>
        </div>

        <div class="container">
            <!-- Promo Banner -->
            <div class="promo-section">
                <h2>Special Promotion</h2>
                <p>Get 20% off on all fresh vegetables this week - Use code: FRESH20</p>
                <p style="font-size: 0.9rem; color: #666;">Valid until July 14, 2026</p>
            </div>

            <!-- Category Section -->
            <div class="category-section">
                <h2 class="section-title">🛍️ Shop by Category</h2>
                <div class="category-scroll">
                    <button class="category-btn active" onclick="filterCategory(this, 'all')">All Products</button>
                    <button class="category-btn" onclick="filterCategory(this, 'vegetables')">🥬 Vegetables</button>
                    <button class="category-btn" onclick="filterCategory(this, 'fruits')">🍎 Fruits</button>
                    <button class="category-btn" onclick="filterCategory(this, 'grains')">🌾 Grains</button>
                    <button class="category-btn" onclick="filterCategory(this, 'poultry')">🥚 Poultry</button>
                    <button class="category-btn" onclick="filterCategory(this, 'herbs')">🌿 Herbs</button>
                </div>
            </div>

            <!-- Products Grid -->
            <div>
                <h2 class="section-title">⭐ Featured Products</h2>
                <div class="product-grid" id="productGrid">
                    <!-- Products loaded here -->
                </div>
            </div>
        </div>
    </div>

    <!-- Favorites Tab -->
    <div id="favoritesTab" class="tab-content">
        <div class="container">
            <div id="favoritesContent"></div>
        </div>
    </div>

    <!-- Orders Tab -->
    <div id="ordersTab" class="tab-content">
        <div class="container">
            <div id="ordersContent"></div>
        </div>
    </div>

    <!-- Product Detail Modal -->
    <div id="productModal" class="modal">
        <button class="modal-close-btn" onclick="closeModal('productModal')">✕</button>
        <div class="modal-content">
            <div class="product-detail-wrapper">
                <!-- Images Section -->
                <div class="product-detail-images">
                    <div class="main-image" id="mainImage"></div>
                    <div class="thumbnail-container" id="thumbnailContainer"></div>
                </div>

                <!-- Info Section -->
                <div class="product-detail-info">
                    <div class="detail-header">
                        <h1 id="detailProductName">Product Name</h1>
                        <div class="seller-info">
                            <div class="seller-avatar" id="sellerAvatar">J</div>
                            <div class="seller-details">
                                <div class="seller-name" id="sellerName">Farmer Name</div>
                                <div class="seller-rating"><span id="sellerRating">4.8</span>⭐ | 2.5K followers</div>
                            </div>
                        </div>
                    </div>

                    <div class="price-section">
                        <div class="price-display">
                            <div class="current-price">₱<span id="detailPrice">0</span></div>
                            <div class="original-price" id="originalPriceDisplay" style="display: none;">₱<span id="detailOriginalPrice">0</span></div>
                            <div class="discount-badge" id="discountBadge" style="display: none;">-<span id="discountPercent">0</span>%</div>
                        </div>
                        <div class="stock-info">
                            <div class="stock-status" id="stockStatus">In Stock</div>
                            <div style="color: #999; font-size: 0.9rem;">Sold: <span id="sold">1.2K+</span></div>
                        </div>
                        
                        <div class="quantity-selector">
                            <label class="qty-label">Quantity:</label>
                            <div class="qty-controls">
                                <button class="qty-btn" onclick="decreaseQty()">−</button>
                                <div class="qty-display" id="qtyDisplay">1</div>
                                <button class="qty-btn" onclick="increaseQty()">+</button>
                            </div>
                        </div>

                        <div class="action-buttons">
                            <button class="btn-cart" onclick="addToCart()">🛒 Add to Cart</button>
                            <button class="btn-buy-now" onclick="buyNow()">Buy Now</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Tabs Section -->
            <div style="padding: 0 2.5rem 2.5rem; border-top: 2px solid #f0f0f0;">
                <div class="details-tabs">
                    <button class="detail-tab active" onclick="switchDetailTab(this, 'description')">Description</button>
                    <button class="detail-tab" onclick="switchDetailTab(this, 'specs')">Specifications</button>
                    <button class="detail-tab" onclick="switchDetailTab(this, 'reviews')">Reviews</button>
                </div>

                <!-- Description Tab -->
                <div id="description" class="detail-content active">
                    <h3 style="color: #16a34a; margin-bottom: 1.5rem; font-weight: 800; font-size: 1.2rem;">Product Description</h3>
                    <p id="detailDescription" style="line-height: 1.8; color: #666; font-size: 1rem;">Product description goes here</p>
                </div>

                <!-- Specs Tab -->
                <div id="specs" class="detail-content">
                    <h3 style="color: #16a34a; margin-bottom: 2rem; font-weight: 800; font-size: 1.2rem;">Specifications</h3>
                    <div class="specifications" id="specsContainer"></div>
                </div>

                <!-- Reviews Tab -->
                <div id="reviews" class="detail-content">
                    <h3 style="color: #16a34a; margin-bottom: 2rem; font-weight: 800; font-size: 1.2rem;">Customer Reviews</h3>
                    <div class="review-header">
                        <div class="overall-rating">
                            <div class="overall-rating-number" id="overallRating">4.8</div>
                            <div class="overall-rating-text">Based on <span id="reviewCount">124</span> reviews</div>
                        </div>
                        <div class="rating-bars">
                            <div class="rating-bar">
                                <div class="bar-label">5⭐</div>
                                <div class="bar-fill"><div class="bar-progress" style="width: 70%;"></div></div>
                                <div class="bar-count">87</div>
                            </div>
                            <div class="rating-bar">
                                <div class="bar-label">4⭐</div>
                                <div class="bar-fill"><div class="bar-progress" style="width: 18%;"></div></div>
                                <div class="bar-count">22</div>
                            </div>
                            <div class="rating-bar">
                                <div class="bar-label">3⭐</div>
                                <div class="bar-fill"><div class="bar-progress" style="width: 8%;"></div></div>
                                <div class="bar-count">10</div>
                            </div>
                        </div>
                    </div>
                    <div class="reviews-container" id="reviewsContainer"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Seller Registration Modal -->
    <div id="sellerModal" class="modal">
        <button class="modal-close-btn" onclick="closeModal('sellerModal')">✕</button>
        <div class="modal-content seller-form-wrapper">
            <div style="padding: 2.5rem;">
                <h2 style="color: #16a34a; margin-bottom: 2rem; font-size: 2rem; font-weight: 800;">Become a Magsaka Seller</h2>
                
                <!-- Progress Indicator -->
                <div class="progress-indicator">
                    <div class="progress-step active" data-step="0">
                        <div class="step-circle">1</div>
                        <div class="step-label">Personal</div>
                    </div>
                    <div class="progress-step" data-step="1">
                        <div class="step-circle">2</div>
                        <div class="step-label">Address</div>
                    </div>
                    <div class="progress-step" data-step="2">
                        <div class="step-circle">3</div>
                        <div class="step-label">Identity</div>
                    </div>
                    <div class="progress-step" data-step="3">
                        <div class="step-circle">4</div>
                        <div class="step-label">Farm</div>
                    </div>
                    <div class="progress-step" data-step="4">
                        <div class="step-circle">5</div>
                        <div class="step-label">Agreement</div>
                    </div>
                </div>

                <!-- Form Sections -->
                <!-- Step 1: Personal Information -->
                <div class="form-section active" data-step="0">
                    <h3 style="color: #212121; margin-bottom: 2rem; font-weight: 700;">Personal Information</h3>
                    <div class="form-group">
                        <label>Full Name *</label>
                        <input type="text" id="fullName" placeholder="Enter your full name">
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Gender *</label>
                            <select id="gender">
                                <option value="">Select Gender</option>
                                <option value="male">Male</option>
                                <option value="female">Female</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Date of Birth *</label>
                            <input type="date" id="dob">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Email *</label>
                        <input type="email" id="email" placeholder="your@email.com">
                    </div>
                    <div class="form-group">
                        <label>Phone *</label>
                        <input type="tel" id="phone" placeholder="09XX-XXX-XXXX">
                    </div>
                </div>

                <!-- Step 2: Address -->
                <div class="form-section" data-step="1">
                    <h3 style="color: #212121; margin-bottom: 2rem; font-weight: 700;">Address Information</h3>
                    <div class="form-group">
                        <label>Street Address *</label>
                        <input type="text" id="street" placeholder="House/Building and street name">
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>City/Municipality *</label>
                            <input type="text" id="city">
                        </div>
                        <div class="form-group">
                            <label>Province *</label>
                            <input type="text" id="province">
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Postal Code *</label>
                            <input type="text" id="postal">
                        </div>
                        <div class="form-group">
                            <label>Region *</label>
                            <input type="text" id="region">
                        </div>
                    </div>
                </div>

                <!-- Step 3: Identity Verification -->
                <div class="form-section" data-step="2">
                    <h3 style="color: #212121; margin-bottom: 2rem; font-weight: 700;">Identity Verification</h3>
                    <div class="form-group">
                        <label>Nationality *</label>
                        <input type="text" id="nationality" placeholder="Your nationality">
                    </div>
                    <div class="form-group">
                        <label>ID Type *</label>
                        <select id="idType">
                            <option value="">Select ID Type</option>
                            <option value="national_id">National ID (NID)</option>
                            <option value="passport">Passport</option>
                            <option value="drivers_license">Driver's License</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>ID Number *</label>
                        <input type="text" id="idNumber" placeholder="Enter your ID number">
                    </div>
                </div>

                <!-- Step 4: Farm Details -->
                <div class="form-section" data-step="3">
                    <h3 style="color: #212121; margin-bottom: 2rem; font-weight: 700;">Farm & Products</h3>
                    <div class="form-group">
                        <label>Farm Name *</label>
                        <input type="text" id="farmName" placeholder="Name of your farm">
                    </div>
                    <div class="form-group">
                        <label>Years of Experience *</label>
                        <select id="experience">
                            <option value="">Select years</option>
                            <option value="0-1">Less than 1 year</option>
                            <option value="1-3">1-3 years</option>
                            <option value="3-5">3-5 years</option>
                            <option value="5-10">5-10 years</option>
                            <option value="10+">10+ years</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Farm Description</label>
                        <textarea id="farmDesc" placeholder="Tell us about your farm..." style="height: 120px;"></textarea>
                    </div>
                </div>

                <!-- Step 5: Agreement -->
                <div class="form-section" data-step="4">
                    <h3 style="color: #212121; margin-bottom: 1.5rem; font-weight: 700;">Terms & Agreement</h3>
                    <div style="background: #f9f9f9; padding: 1.5rem; border-radius: 10px; margin-bottom: 2rem; max-height: 250px; overflow-y: auto;">
                        <h4 style="color: #16a34a; margin-bottom: 1rem; font-weight: 700;">Magsaka Seller Agreement</h4>
                        <p style="font-size: 0.9rem; line-height: 1.8; color: #666;">
                            <strong>1. Commitment to Quality</strong> - All items must be fresh and meet health standards.<br><br>
                            <strong>2. Honest Pricing</strong> - Maintain fair and transparent pricing.<br><br>
                            <strong>3. Timely Delivery</strong> - Ensure products are delivered within agreed timeframes.<br><br>
                            <strong>4. Customer Service</strong> - Respond to inquiries within 24 hours.<br><br>
                            <strong>5. Payment Processing</strong> - 5% commission on successful transactions.
                        </p>
                    </div>
                    <div style="display: flex; flex-direction: column; gap: 0.75rem;">
                        <label style="display: flex; align-items: center; gap: 0.75rem; cursor: pointer; font-weight: 500;">
                            <input type="checkbox" id="agree-terms"> I agree to the Terms & Conditions *
                        </label>
                        <label style="display: flex; align-items: center; gap: 0.75rem; cursor: pointer; font-weight: 500;">
                            <input type="checkbox" id="agree-quality"> I commit to high quality standards
                        </label>
                        <label style="display: flex; align-items: center; gap: 0.75rem; cursor: pointer; font-weight: 500;">
                            <input type="checkbox" id="agree-delivery"> I agree to deliver on time
                        </label>
                    </div>
                </div>

                <!-- Navigation Buttons -->
                <div style="display: flex; gap: 1rem; margin-top: 2.5rem;">
                    <button id="prevBtn" style="display: none; flex: 1; padding: 1rem; background: #e5e7eb; border: none; border-radius: 10px; cursor: pointer; font-weight: 700; transition: all 0.3s;" onclick="previousSellerStep()">← Previous</button>
                    <button id="nextBtn" style="flex: 1; padding: 1rem; background: linear-gradient(135deg, #16a34a, #22c55e); color: white; border: none; border-radius: 10px; cursor: pointer; font-weight: 700; transition: all 0.3s;" onclick="nextSellerStep()">Next →</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h4>About Magsaka</h4>
                <ul>
                    <li><a href="#">About Us</a></li>
                    <li><a href="#">Our Mission</a></li>
                    <li><a href="#">Blog</a></li>
                    <li><a href="#">Careers</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h4>Customer Service</h4>
                <ul>
                    <li><a href="#">Help Center</a></li>
                    <li><a href="#">Contact Us</a></li>
                    <li><a href="#">FAQ</a></li>
                    <li><a href="#">Shipping Info</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h4>For Farmers</h4>
                <ul>
                    <li><a onclick="openModal('sellerModal')">Become a Seller</a></li>
                    <li><a href="#">Seller Resources</a></li>
                    <li><a href="#">Pricing</a></li>
                    <li><a href="#">Support</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h4>Follow Us</h4>
                <ul>
                    <li><a href="#">Facebook</a></li>
                    <li><a href="#">Instagram</a></li>
                    <li><a href="#">Twitter</a></li>
                    <li><a href="#">TikTok</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 Magsaka. All rights reserved. | Bringing Fresh Farms to Your Doorstep</p>
        </div>
    </footer>

    <script>
        // Enhanced Product Database
        const products = [
            {
                id: 1,
                name: 'Fresh Crisp Lettuce',
                category: 'vegetables',
                price: 45,
                farmer: 'Farmer Juan',
                farmerInitial: 'J',
                rating: 4.8,
                reviews: 124,
                sold: '1.2K',
                description: 'Our premium fresh lettuce is carefully selected and picked at peak ripeness. Grown without harmful pesticides, this crisp green lettuce is perfect for salads and healthy meals. Each bunch is fresh and packed with nutrients.',
                images: [
                    'https://images.unsplash.com/photo-1511621776486-a01980e01a18?w=500&h=500&fit=crop',
                    'https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=500&h=500&fit=crop',
                    'https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '500g per bunch' },
                    { label: 'Origin', value: 'Local Farm' },
                    { label: 'Certification', value: 'Organic' },
                    { label: 'Shelf Life', value: '7-10 days' }
                ],
                discount: 20,
                reviews_list: [
                    {
                        user: 'Maria Santos',
                        date: '2 days ago',
                        rating: 5,
                        text: 'Very fresh and crispy! Arrived in perfect condition. Will definitely order again!',
                        images: ['https://images.unsplash.com/photo-1511621776486-a01980e01a18?w=100&h=100&fit=crop']
                    },
                    {
                        user: 'Juan Dela Cruz',
                        date: '5 days ago',
                        rating: 5,
                        text: 'Best lettuce I\'ve bought from online. Great quality and fast delivery!',
                        images: []
                    }
                ]
            },
            {
                id: 2,
                name: 'Sweet Red Apples',
                category: 'fruits',
                price: 120,
                farmer: 'Farmer Maria',
                farmerInitial: 'M',
                rating: 4.9,
                reviews: 89,
                sold: '850',
                description: 'Deliciously sweet red apples grown in our farm with natural farming methods. High in vitamin C and fiber, perfect for a healthy snack. Each apple is hand-picked to ensure maximum freshness and taste.',
                images: [
                    'https://images.unsplash.com/photo-1560806887-1295db8e212f?w=500&h=500&fit=crop',
                    'https://images.unsplash.com/photo-1368175227541-37394c78b2c9?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '1kg (6-8 pieces)' },
                    { label: 'Variety', value: 'Red Delicious' },
                    { label: 'Harvest Season', value: 'Peak Season' },
                    { label: 'Sweetness Level', value: 'High (8/10)' }
                ],
                discount: 0,
                reviews_list: [
                    {
                        user: 'Pedro Reyes',
                        date: '3 days ago',
                        rating: 5,
                        text: 'Absolutely delicious! The sweetest apples I\'ve ever had!',
                        images: []
                    }
                ]
            },
            {
                id: 3,
                name: 'Fresh Orange Carrots',
                category: 'vegetables',
                price: 60,
                farmer: 'Farmer Pedro',
                farmerInitial: 'P',
                rating: 4.7,
                reviews: 156,
                sold: '2.1K',
                description: 'Bright orange carrots packed with beta-carotene and natural sweetness. Freshly harvested from our farm, these carrots are perfect for juicing, cooking, or eating raw.',
                images: [
                    'https://images.unsplash.com/photo-1447621334519-c073db35eebf?w=500&h=500&fit=crop',
                    'https://images.unsplash.com/photo-1585518419759-9e42ce3b3919?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '500g bundle' },
                    { label: 'Type', value: 'Fresh Root Vegetable' },
                    { label: 'Color', value: 'Bright Orange' },
                    { label: 'Farm Fresh', value: 'Harvested within 24 hours' }
                ],
                discount: 20,
                reviews_list: []
            },
            {
                id: 4,
                name: 'Ripe Organic Tomatoes',
                category: 'vegetables',
                price: 75,
                farmer: 'Farmer Rosa',
                farmerInitial: 'R',
                rating: 4.9,
                reviews: 203,
                sold: '3.5K',
                description: 'Premium organic tomatoes grown with sustainable farming practices. Perfectly ripe with rich tomato flavor.',
                images: [
                    'https://images.unsplash.com/photo-1592841519267-6b6ba27cbbf1?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '1kg (4-5 medium)' },
                    { label: 'Type', value: 'Heirloom Tomato' },
                    { label: 'Ripeness', value: 'Perfectly Ripe' },
                    { label: 'Acidity Level', value: 'Balanced' }
                ],
                discount: 20,
                reviews_list: []
            },
            {
                id: 5,
                name: 'Premium Rice',
                category: 'grains',
                price: 220,
                farmer: 'Farmer Luis',
                farmerInitial: 'L',
                rating: 5.0,
                reviews: 312,
                sold: '5.2K',
                description: 'High-quality premium rice variety with perfect grain length and aroma. Stone-polished and carefully sorted.',
                images: [
                    'https://images.unsplash.com/photo-1596040124786-8b408f76cce0?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '5kg' },
                    { label: 'Variety', value: 'Long Grain' },
                    { label: 'Moisture', value: '12%' },
                    { label: 'Purity', value: '99.9%' }
                ],
                discount: 0,
                reviews_list: []
            },
            {
                id: 6,
                name: 'Farm Fresh Eggs',
                category: 'poultry',
                price: 90,
                farmer: 'Farmer Ana',
                farmerInitial: 'A',
                rating: 4.9,
                reviews: 187,
                sold: '2.8K',
                description: 'Fresh eggs from free-range chickens. No antibiotics or harmful chemicals. Rich golden yolks.',
                images: [
                    'https://images.unsplash.com/photo-1599599810694-b5ac4dd26626?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Quantity', value: '1 dozen (12 pieces)' },
                    { label: 'Type', value: 'Free-Range' },
                    { label: 'Yolk Color', value: 'Golden Yellow' },
                    { label: 'Size', value: 'Large' }
                ],
                discount: 0,
                reviews_list: []
            },
            {
                id: 7,
                name: 'Fresh Strawberries',
                category: 'fruits',
                price: 150,
                farmer: 'Farmer Carlos',
                farmerInitial: 'C',
                rating: 4.8,
                reviews: 98,
                sold: '920',
                description: 'Sweet and juicy strawberries picked at peak ripeness. Perfect for fresh eating, desserts, or smoothies.',
                images: [
                    'https://images.unsplash.com/photo-1464454709131-ffd692591ee5?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '500g' },
                    { label: 'Ripeness', value: 'Peak Red' },
                    { label: 'Variety', value: 'Local Sweet Variety' },
                    { label: 'Harvest', value: 'Same Day' }
                ],
                discount: 0,
                reviews_list: []
            },
            {
                id: 8,
                name: 'Organic Spinach Bundle',
                category: 'vegetables',
                price: 55,
                farmer: 'Farmer Sophie',
                farmerInitial: 'S',
                rating: 4.7,
                reviews: 167,
                sold: '1.8K',
                description: 'Fresh organic spinach packed with iron and nutrients. Tender green leaves perfect for salads and cooking.',
                images: [
                    'https://images.unsplash.com/photo-1566781202341-96ac07b44d6d?w=500&h=500&fit=crop'
                ],
                specs: [
                    { label: 'Weight', value: '300g' },
                    { label: 'Type', value: 'Organic' },
                    { label: 'Freshness', value: 'Harvested Today' },
                    { label: 'Iron Content', value: 'High' }
                ],
                discount: 20,
                reviews_list: []
            }
        ];

        let favorites = [];
        let orders = [];
        let currentDetailProduct = null;
        let currentDetailQty = 1;
        let currentSellerStep = 0;

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            renderProducts('all');
            loadFromLocalStorage();
        });

        // Render Products
        function renderProducts(category) {
            const grid = document.getElementById('productGrid');
            grid.innerHTML = '';

            const filtered = category === 'all' ? products : products.filter(p => p.category === category);

            filtered.forEach(product => {
                const isFav = favorites.includes(product.id);
                const card = document.createElement('div');
                card.className = 'product-card';
                card.onclick = () => openProductDetail(product.id);
                card.innerHTML = `
                    <div class="product-image-wrapper">
                        <div class="product-image" style="background-image: url('${product.images[0]}')"></div>
                        ${product.discount > 0 ? `<div class="product-badge">-${product.discount}%</div>` : ''}
                        <div class="sold-badge">Sold ${product.sold}</div>
                    </div>
                    <div class="product-info">
                        <div class="product-farmer">${product.farmer}</div>
                        <div class="product-name">${product.name}</div>
                        <div class="product-rating">
                            <span class="rating-stars">★★★★★</span>
                            <span class="rating-count">${product.rating} (${product.reviews})</span>
                        </div>
                        <div class="product-footer">
                            <div class="product-price">
                                ₱${Math.round(product.price * (1 - product.discount / 100))}
                                ${product.discount > 0 ? `<span class="product-price-original">₱${product.price}</span>` : ''}
                            </div>
                            <div class="product-actions">
                                <button class="btn-favorite ${isFav ? 'favorited' : ''}" onclick="event.stopPropagation(); toggleFavorite(${product.id})">${isFav ? '❤️' : '♡'}</button>
                                <button class="btn-buy" onclick="event.stopPropagation(); openProductDetail(${product.id})">View</button>
                            </div>
                        </div>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        // Open Product Detail
        function openProductDetail(productId) {
            const product = products.find(p => p.id === productId);
            currentDetailProduct = product;
            currentDetailQty = 1;

            document.getElementById('detailProductName').textContent = product.name;
            document.getElementById('detailDescription').textContent = product.description;
            document.getElementById('detailPrice').textContent = Math.round(product.price * (1 - product.discount / 100));
            document.getElementById('detailOriginalPrice').textContent = product.price;
            document.getElementById('discountPercent').textContent = product.discount;
            document.getElementById('sellerName').textContent = product.farmer;
            document.getElementById('sellerAvatar').textContent = product.farmerInitial;
            document.getElementById('sellerRating').textContent = product.rating;
            document.getElementById('sold').textContent = product.sold;
            document.getElementById('overallRating').textContent = product.rating;
            document.getElementById('reviewCount').textContent = product.reviews;
            document.getElementById('qtyDisplay').textContent = '1';

            if (product.discount > 0) {
                document.getElementById('originalPriceDisplay').style.display = 'inline';
                document.getElementById('discountBadge').style.display = 'inline-block';
            } else {
                document.getElementById('originalPriceDisplay').style.display = 'none';
                document.getElementById('discountBadge').style.display = 'none';
            }

            document.getElementById('mainImage').style.backgroundImage = `url('${product.images[0]}')`;
            const thumbContainer = document.getElementById('thumbnailContainer');
            thumbContainer.innerHTML = product.images.map((img, idx) => `
                <div class="thumbnail ${idx === 0 ? 'active' : ''}" style="background-image: url('${img}')" onclick="changeMainImage('${img}', this)"></div>
            `).join('');

            const specsContainer = document.getElementById('specsContainer');
            specsContainer.innerHTML = product.specs.map(spec => `
                <div class="spec-item">
                    <div class="spec-label">${spec.label}</div>
                    <div class="spec-value">${spec.value}</div>
                </div>
            `).join('');

            const reviewsContainer = document.getElementById('reviewsContainer');
            reviewsContainer.innerHTML = product.reviews_list.map(review => `
                <div class="review-item">
                    <div class="review-header-item">
                        <div class="review-user">${review.user}</div>
                        <div class="review-date">${review.date}</div>
                    </div>
                    <div class="review-rating">${'★'.repeat(review.rating)}${'☆'.repeat(5-review.rating)}</div>
                    <div class="review-text">${review.text}</div>
                </div>
            `).join('');

            openModal('productModal');
        }

        // Change Main Image
        function changeMainImage(img, element) {
            document.getElementById('mainImage').style.backgroundImage = `url('${img}')`;
            document.querySelectorAll('.thumbnail').forEach(t => t.classList.remove('active'));
            element.classList.add('active');
        }

        // Quantity Controls
        function increaseQty() {
            currentDetailQty++;
            document.getElementById('qtyDisplay').textContent = currentDetailQty;
        }

        function decreaseQty() {
            if (currentDetailQty > 1) {
                currentDetailQty--;
                document.getElementById('qtyDisplay').textContent = currentDetailQty;
            }
        }

        // Add to Cart
        function addToCart() {
            showToast(`✅ Added ${currentDetailQty}x ${currentDetailProduct.name} to cart!`, 'success');
        }

        // Buy Now
        function buyNow() {
            const order = {
                id: 'ORD' + Math.random().toString(36).substr(2, 9).toUpperCase(),
                product: currentDetailProduct.name,
                quantity: currentDetailQty,
                price: currentDetailProduct.price,
                discount: currentDetailProduct.discount,
                total: Math.round(currentDetailProduct.price * (1 - currentDetailProduct.discount / 100) * currentDetailQty + 50),
                date: new Date().toLocaleDateString(),
                status: 'Processing'
            };

            orders.push(order);
            saveToLocalStorage();
            showToast('✅ Order placed successfully!', 'success');
            closeModal('productModal');
            setTimeout(() => switchTab('orders'), 1500);
        }

        // Switch Detail Tabs
        function switchDetailTab(btn, tabName) {
            document.querySelectorAll('.detail-tab').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.detail-content').forEach(c => c.classList.remove('active'));
            btn.classList.add('active');
            document.getElementById(tabName).classList.add('active');
        }

        // Filter Category
        function filterCategory(btn, category) {
            document.querySelectorAll('.category-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            renderProducts(category);
        }

        // Toggle Favorite
        function toggleFavorite(productId) {
            if (favorites.includes(productId)) {
                favorites = favorites.filter(id => id !== productId);
                showToast('Removed from favorites', 'info');
            } else {
                favorites.push(productId);
                showToast('Added to favorites ❤️', 'success');
            }
            saveToLocalStorage();
            updateFavCount();
            renderProducts('all');
        }

        // Seller Form Navigation
        function nextSellerStep() {
            if (currentSellerStep < 4) {
                currentSellerStep++;
                updateSellerForm();
            } else {
                submitSellerForm();
            }
        }

        function previousSellerStep() {
            if (currentSellerStep > 0) {
                currentSellerStep--;
                updateSellerForm();
            }
        }

        function updateSellerForm() {
            document.querySelectorAll('.form-section').forEach(s => s.classList.remove('active'));
            document.querySelector(`.form-section[data-step="${currentSellerStep}"]`).classList.add('active');

            document.querySelectorAll('.progress-step').forEach((step, idx) => {
                step.classList.remove('active', 'completed');
                if (idx < currentSellerStep) {
                    step.classList.add('completed');
                } else if (idx === currentSellerStep) {
                    step.classList.add('active');
                }
            });

            const prevBtn = document.getElementById('prevBtn');
            const nextBtn = document.getElementById('nextBtn');

            prevBtn.style.display = currentSellerStep > 0 ? 'block' : 'none';
            nextBtn.textContent = currentSellerStep === 4 ? 'Submit ✓' : 'Next →';
        }

        function submitSellerForm() {
            if (!document.getElementById('agree-terms').checked) {
                showToast('Please agree to all terms', 'error');
                return;
            }

            const sellerData = {
                fullName: document.getElementById('fullName').value,
                email: document.getElementById('email').value,
                farmName: document.getElementById('farmName').value,
                submittedAt: new Date().toLocaleDateString(),
                status: 'Under Review'
            };

            localStorage.setItem('sellerApplication', JSON.stringify(sellerData));
            showToast('✅ Application submitted! Review in 3-5 business days.', 'success');
            closeModal('sellerModal');
            currentSellerStep = 0;
            updateSellerForm();
        }

        // Modal Functions
        function openModal(id) {
            document.getElementById(id).classList.add('show');
            document.body.style.overflow = 'hidden';
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove('show');
            document.body.style.overflow = 'auto';
        }

        // Switch Tabs
        function switchTab(tab) {
            document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));

            if (tab === 'shop') {
                document.getElementById('shopTab').classList.add('active');
            } else if (tab === 'favorites') {
                document.getElementById('favoritesTab').classList.add('active');
                renderFavorites();
            } else if (tab === 'orders') {
                document.getElementById('ordersTab').classList.add('active');
                renderOrders();
            }

            event.target?.classList.add('active');
        }

        // Render Favorites
        function renderFavorites() {
            const content = document.getElementById('favoritesContent');
            const favProducts = products.filter(p => favorites.includes(p.id));

            if (favProducts.length === 0) {
                content.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">❤️</div>
                        <h3>No Favorites Yet</h3>
                        <p>Start saving your favorite products!</p>
                        <button class="nav-btn" onclick="switchTab('shop')">Continue Shopping</button>
                    </div>
                `;
                return;
            }

            content.innerHTML = `<div class="product-grid">${favProducts.map(p => `
                <div class="product-card" onclick="openProductDetail(${p.id})">
                    <div class="product-image-wrapper">
                        <div class="product-image" style="background-image: url('${p.images[0]}')"></div>
                    </div>
                    <div class="product-info">
                        <div class="product-farmer">${p.farmer}</div>
                        <div class="product-name">${p.name}</div>
                        <div class="product-footer">
                            <div class="product-price">₱${Math.round(p.price * (1 - p.discount / 100))}</div>
                            <div class="product-actions">
                                <button class="btn-favorite favorited" onclick="event.stopPropagation(); toggleFavorite(${p.id})">❤️</button>
                                <button class="btn-buy" onclick="event.stopPropagation(); openProductDetail(${p.id})">View</button>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('')}</div>`;
        }

        // Render Orders
        function renderOrders() {
            const content = document.getElementById('ordersContent');

            if (orders.length === 0) {
                content.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">📦</div>
                        <h3>No Orders Yet</h3>
                        <p>Place your first order to see it here</p>
                        <button class="nav-btn" onclick="switchTab('shop')">Shop Now</button>
                    </div>
                `;
                return;
            }

            content.innerHTML = `<div>${orders.map(order => `
                <div style="background: white; padding: 2rem; border-radius: 14px; margin-bottom: 1.5rem; box-shadow: 0 2px 12px rgba(0,0,0,0.08); border-left: 5px solid #16a34a;">
                    <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; align-items: start;">
                        <div>
                            <div style="font-weight: 800; color: #212121; font-size: 1.1rem;">Order ${order.id}</div>
                            <div style="font-size: 0.9rem; color: #999; margin-top: 0.4rem;">${order.date}</div>
                        </div>
                        <div style="text-align: right;">
                            <div style="color: #16a34a; font-weight: 800; font-size: 1.1rem;">${order.status}</div>
                        </div>
                    </div>
                    <div style="padding-top: 1.5rem; border-top: 2px solid #f0f0f0;">
                        <div style="display: flex; justify-content: space-between; margin-bottom: 1rem;">
                            <span style="color: #666;">${order.product} <strong style="color: #212121;">×${order.quantity}</strong></span>
                            <strong style="font-size: 1.2rem; color: #16a34a;">₱${order.total}</strong>
                        </div>
                    </div>
                </div>
            `).join('')}</div>`;
        }

        // Update Favorites Count
        function updateFavCount() {
            document.getElementById('favCount').textContent = favorites.length;
        }

        // Toast Notification
        function showToast(message, type = 'info') {
            const toast = document.createElement('div');
            toast.className = `toast ${type}`;
            toast.textContent = message;
            document.body.appendChild(toast);

            setTimeout(() => {
                toast.style.animation = 'slideIn 0.3s reverse';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        // Local Storage
        function saveToLocalStorage() {
            localStorage.setItem('magsaka_favorites', JSON.stringify(favorites));
            localStorage.setItem('magsaka_orders', JSON.stringify(orders));
        }

        function loadFromLocalStorage() {
            favorites = JSON.parse(localStorage.getItem('magsaka_favorites') || '[]');
            orders = JSON.parse(localStorage.getItem('magsaka_orders') || '[]');
            updateFavCount();
        }

        // Search
        document.getElementById('searchInput').addEventListener('input', (e) => {
            const term = e.target.value.toLowerCase().trim();
            if (term) {
                const grid = document.getElementById('productGrid');
                const filtered = products.filter(p => 
                    p.name.toLowerCase().includes(term) || 
                    p.farmer.toLowerCase().includes(term)
                );
                grid.innerHTML = '';
                filtered.forEach(p => {
                    const card = document.createElement('div');
                    card.className = 'product-card';
                    card.onclick = () => openProductDetail(p.id);
                    card.innerHTML = `
                        <div class="product-image-wrapper">
                            <div class="product-image" style="background-image: url('${p.images[0]}')"></div>
                        </div>
                        <div class="product-info">
                            <div class="product-farmer">${p.farmer}</div>
                            <div class="product-name">${p.name}</div>
                            <div class="product-footer">
                                <div class="product-price">₱${Math.round(p.price * (1 - p.discount / 100))}</div>
                                <div class="product-actions">
                                    <button class="btn-favorite" onclick="event.stopPropagation(); toggleFavorite(${p.id})">♡</button>
                                    <button class="btn-buy" onclick="event.stopPropagation(); openProductDetail(${p.id})">View</button>
                                </div>
                            </div>
                        </div>
                    `;
                    grid.appendChild(card);
                });
            } else {
                renderProducts('all');
            }
        });

        // Close modal on escape
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                document.querySelectorAll('.modal.show').forEach(m => m.classList.remove('show'));
                document.body.style.overflow = 'auto';
            }
        });

        // Close modal on outside click
        document.querySelectorAll('.modal').forEach(modal => {
            modal.addEventListener('click', (e) => {
                if (e.target === modal) {
                    modal.classList.remove('show');
                    document.body.style.overflow = 'auto';
                }
            });
        });
    </script>
</body>
</html>
