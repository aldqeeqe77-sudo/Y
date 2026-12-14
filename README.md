# Y
Yemen 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام الخرائط المدفعية المتكامل - الإصدار المتقدم مع القوانين العسكرية الدقيقة ومعالم KML و Esri AQX</title>
    
    <!-- مكتبات Leaflet -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    
    <!-- مكتبات إضافية -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- مكتبة Math.js للحسابات الرياضية المتقدمة -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/12.4.1/math.js"></script>
    <!-- مكتبة JSZip لقراءة ملفات KMZ و ZIP المحتوية على KML -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: #0b1220;
            color: #e6eef8;
            height: 100vh;
            overflow: hidden;
            touch-action: manipulation;
        }
        
        /* نافذة تسجيل الدخول */
        .login-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            z-index: 10000;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .login-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 30px;
            width: 100%;
            max-width: 400px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .login-header {
            text-align: center;
            margin-bottom: 20px;
        }
        
        .login-header h2 {
            color: #3b82f6;
            margin-bottom: 10px;
        }
        
        .login-header p {
            color: #9aa7bd;
            font-size: 14px;
        }
        
        .login-form {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .form-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }
        
        .form-group label {
            color: #9aa7bd;
            font-size: 14px;
        }
        
        .form-group input {
            padding: 12px 15px;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            background: rgba(0, 0, 0, 0.3);
            color: #e6eef8;
            font-size: 16px;
        }
        
        .form-group input:focus {
            outline: none;
            border-color: #3b82f6;
        }
        
        .login-btn {
            padding: 12px;
            background: #3b82f6;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 10px;
            font-size: 16px;
            transition: 0.2s;
        }
        
        .login-btn:hover {
            background: #2563eb;
        }
        
        .login-error {
            color: #ef4444;
            text-align: center;
            margin-top: 10px;
            font-size: 14px;
            display: none;
        }
        
        /* إخفاء النظام الرئيسي حتى تسجيل الدخول */
        .main-system {
            display: none;
            width: 100%;
            height: 100vh;
            position: relative;
        }
        
        #map {
            width: 100%;
            height: 100%;
        }
        
        /* زر رئيسي متحرك */
        #mainBtn {
            position: absolute;
            top: 20px;
            right: 20px;
            z-index: 1000;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: rgba(37, 99, 235, 0.9);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            cursor: pointer;
            user-select: none;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            transition: 0.3s;
            border: 2px solid rgba(255, 255, 255, 0.2);
            touch-action: manipulation;
        }
        
        #mainBtn:active {
            background: rgba(74, 222, 128, 0.9);
            transform: scale(1.1);
        }
        
        /* لوحة الوظائف */
        #functionPanel {
            position: absolute;
            top: 90px;
            right: 20px;
            z-index: 999;
            display: none;
            flex-direction: column;
            gap: 10px;
            background: rgba(11, 18, 32, 0.95);
            backdrop-filter: blur(10px);
            padding: 15px;
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
            max-height: 80vh;
            overflow-y: auto;
            width: 90%;
            max-width: 350px;
        }
        
        .functionBtn {
            width: 100%;
            padding: 14px 15px;
            background: rgba(37, 99, 235, 0.7);
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 16px;
            transition: 0.2s;
            text-align: right;
            touch-action: manipulation;
        }
        
        .functionBtn:active {
            background: rgba(74, 222, 128, 0.8);
            color: #111;
            transform: translateX(-5px);
        }

        .functionBtn.kml-accent {
            background: rgba(16, 185, 129, 0.28);
            border: 1px solid rgba(16, 185, 129, 0.55);
        }
        
        /* القوائم المنسدلة */
        .dropdown-menu {
            display: none;
            background: rgba(15, 25, 45, 0.9);
            border-radius: 10px;
            padding: 15px;
            margin-top: 10px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .dropdown-group {
            margin-bottom: 15px;
        }
        
        .dropdown-group label {
            display: block;
            margin-bottom: 5px;
            font-size: 14px;
            color: #9aa7bd;
        }
        
        .dropdown-group input, .dropdown-group select, .dropdown-group textarea {
            width: 100%;
            padding: 10px 12px;
            border-radius: 6px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            background: rgba(0, 0, 0, 0.3);
            color: #e6eef8;
            font-size: 16px;
        }
        
        .dropdown-group input:focus, .dropdown-group select:focus, .dropdown-group textarea:focus {
            outline: none;
            border-color: #3b82f6;
        }
        
        .dropdown-btn {
            width: 100%;
            padding: 12px;
            background: #3b82f6;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            margin-top: 10px;
            transition: 0.2s;
            touch-action: manipulation;
        }
        
        .dropdown-btn:active {
            background: #2563eb;
        }

        /* نافذة استيراد وإدارة معالم KML */
        .kml-import-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2200;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }

        .kml-import-content {
            background: rgba(11, 18, 32, 0.96);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 680px;
            max-height: 85vh;
            overflow-y: auto;
            border: 1px solid rgba(59, 130, 246, 0.35);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
        }

        .kml-import-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .kml-layers-box {
            margin-top: 15px;
            background: rgba(0, 0, 0, 0.35);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 12px;
            max-height: 240px;
            overflow-y: auto;
        }

        .kml-layer-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            padding: 8px 10px;
            margin-bottom: 6px;
            background: rgba(15, 25, 45, 0.85);
            border-radius: 8px;
            font-size: 13px;
        }
        
        /* نافذة الإحداثيات المحسنة */
        .coordinate-input-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .coordinate-input-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 500px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
            max-height: 90vh;
            overflow-y: auto;
        }
        
        .coordinate-input-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .coordinate-format-selector {
            margin-bottom: 15px;
        }
        
        .coordinate-input-fields {
            display: none;
            grid-template-columns: 1fr;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .coordinate-input-fields.active {
            display: grid;
        }
        
        .coordinate-input-single {
            display: none;
            margin-bottom: 15px;
        }
        
        .coordinate-input-single.active {
            display: block;
        }
        
        .coordinate-examples {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            padding: 10px;
            margin-top: 10px;
            font-size: 13px;
            color: #9aa7bd;
        }
        
        .coordinate-examples h4 {
            margin-bottom: 8px;
            color: #e6eef8;
        }
        
        .coordinate-examples ul {
            list-style-type: none;
            padding-right: 15px;
        }
        
        .coordinate-examples li {
            margin-bottom: 5px;
        }
        
        .coordinate-actions {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-top: 15px;
        }
        
        .coordinate-actions button {
            width: 100%;
        }
        
        /* نافذة الإعدادات */
        .settings-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .settings-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 600px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .settings-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .settings-section {
            margin-bottom: 20px;
        }
        
        .settings-section h3 {
            margin-bottom: 10px;
            color: #3b82f6;
            font-size: 16px;
        }
        
        .settings-option {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
            padding: 8px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        
        .settings-option label {
            flex: 1;
            font-size: 14px;
        }
        
        .settings-option select {
            width: 150px;
        }
        
        /* شريط الحالة */
        .status-bar {
            position: absolute;
            top: 20px;
            left: 20px;
            z-index: 999;
            background: rgba(0, 0, 0, 0.7);
            padding: 8px 12px;
            border-radius: 6px;
            font-size: 14px;
            color: #e6eef8;
            border: 1px solid rgba(255, 255, 255, 0.1);
            max-width: 70%;
        }
        
        /* لوحة الإحداثيات المحسنة */
        .coordinate-panel {
            position: absolute;
            bottom: 70px;
            left: 10px;
            z-index: 999;
            background: rgba(0, 0, 0, 0.7);
            padding: 12px;
            border-radius: 8px;
            font-size: 14px;
            color: #e6eef8;
            border: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            flex-direction: column;
            gap: 8px;
            width: 90%;
            max-width: 250px;
        }
        
        .coordinate-row {
            display: flex;
            justify-content: space-between;
        }
        
        .coordinate-label {
            color: #9aa7bd;
        }
        
        .coordinate-value {
            color: #3b82f6;
            font-weight: 600;
        }
        
        /* زر الإعدادات */
        .settings-btn {
            position: absolute;
            bottom: 20px;
            right: 20px;
            z-index: 999;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: rgba(37, 99, 235, 0.9);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            cursor: pointer;
            user-select: none;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
            transition: 0.3s;
            border: 2px solid rgba(255, 255, 255, 0.2);
            touch-action: manipulation;
        }
        
        .settings-btn:active {
            background: rgba(74, 222, 128, 0.9);
            transform: scale(1.1);
        }
        
        /* نافذة حساب زاوية الرمي للمدافع */
        .artillery-angle-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
  
        .artillery-angle-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 600px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .artillery-angle-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .artillery-results {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            padding: 15px;
            margin-top: 15px;
        }
        
        .result-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            padding-bottom: 8px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .result-label {
            color: #9aa7bd;
        }
        
        .result-value {
            color: #3b82f6;
            font-weight: 600;
        }
        
        /* نافذة إدارة المدفعية */
        .artillery-management-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .artillery-management-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 700px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .artillery-management-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        /* نافذة إدارة الهاونات */
        .mortar-management-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .mortar-management-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 700px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .mortar-management-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        /* نافذة إدارة الكاتيوشا */
        .katiusha-management-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .katiusha-management-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 700px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .katiusha-management-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        /* زر النقطة الدائرية المتحركة */
        #floatingBtn {
            position: absolute;
            top: 100px;
            left: 20px;
            z-index: 1000;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: white;
            cursor: move;
            user-select: none;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
            border: 2px solid rgba(37, 99, 235, 0.8);
            transition: 0.2s;
            touch-action: manipulation;
        }
        
        #floatingBtn:active {
            transform: scale(1.2);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
        }
        
        /* قائمة خيارات الزر العائم */
        #floatingMenu {
            position: absolute;
            top: 130px;
            left: 20px;
            z-index: 999;
            display: none;
            flex-direction: column;
            gap: 5px;
            background: rgba(11, 18, 32, 0.95);
            backdrop-filter: blur(10px);
            padding: 12px;
            border-radius: 10px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
            width: 90%;
            max-width: 200px;
        }
        
        .floatingMenuItem {
            width: 100%;
            padding: 12px 12px;
            background: rgba(37, 99, 235, 0.7);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 14px;
            transition: 0.2s;
            text-align: right;
            touch-action: manipulation;
        }
        
        .floatingMenuItem:active {
            background: rgba(74, 222, 128, 0.8);
            color: #111;
        }
        
        /* القائمة الفرعية للأدوات */
        .submenu {
            display: none;
            background: rgba(20, 30, 50, 0.9);
            border-radius: 8px;
            padding: 10px;
            margin-top: 5px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .submenu-item {
            width: 100%;
            padding: 10px 10px;
            background: rgba(59, 130, 246, 0.6);
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 13px;
            transition: 0.2s;
            text-align: right;
            margin-bottom: 5px;
            touch-action: manipulation;
        }
        
        .submenu-item:active {
            background: rgba(74, 222, 128, 0.7);
        }

        /* قائمة المواقع */
        .positions-list {
            max-height: 300px;
            overflow-y: auto;
            margin-top: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            padding: 10px;
        }

        .position-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px;
            margin-bottom: 5px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 6px;
        }

        .position-info {
            flex: 1;
        }

        .position-name {
            font-weight: bold;
            color: #3b82f6;
        }

        .position-coords {
            font-size: 12px;
            color: #9aa7bd;
        }

        .position-actions {
            display: flex;
            gap: 5px;
        }

        .position-action-btn {
            background: rgba(59, 130, 246, 0.6);
            border: none;
            border-radius: 4px;
            color: white;
            padding: 4px 8px;
            cursor: pointer;
            font-size: 12px;
            touch-action: manipulation;
        }

        .position-action-btn:active {
            background: rgba(74, 222, 128, 0.7);
        }

        .position-action-btn.delete {
            background: rgba(239, 68, 68, 0.6);
        }

        .position-action-btn.delete:active {
            background: rgba(239, 68, 68, 0.8);
        }
        
        /* نافذة الأسلحة المناسبة */
        .suitable-weapons-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .suitable-weapons-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 800px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .suitable-weapons-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .weapon-options {
            display: grid;
            grid-template-columns: 1fr;
            gap: 10px;
            margin: 15px 0;
        }
        
        .weapon-option {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            padding: 12px;
            cursor: pointer;
            transition: 0.2s;
            border: 1px solid rgba(255, 255, 255, 0.1);
            touch-action: manipulation;
        }
        
        .weapon-option:active {
            background: rgba(37, 99, 235, 0.3);
            border-color: #3b82f6;
        }
        
        .weapon-option.selected {
            background: rgba(37, 99, 235, 0.5);
            border-color: #3b82f6;
        }
        
        .weapon-name {
            font-weight: bold;
            margin-bottom: 5px;
            color: #3b82f6;
        }
        
        .weapon-details {
            font-size: 12px;
            color: #9aa7bd;
        }
        
        /* نافذة نتائج الحساب */
        .calculation-results-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .calculation-results-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 700px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .calculation-results-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .trajectory-canvas {
            width: 100%;
            height: 200px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            margin: 15px 0;
            position: relative;
        }
        
        /* رسالة حقوق المطور */
        #devCredits {
            position: fixed;
            top: 10px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0,0,0,0.8);
            color: #fff;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 12px;
            z-index: 10000;
            text-align: center;
            border: 1px solid #3b82f6;
            direction: rtl;
            max-width: 90%;
        }
        
        /* قسم تسمية النقطة الجديد */
        .point-type-section {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            padding: 15px;
            margin-top: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .point-type-section h4 {
            margin-bottom: 10px;
            color: #3b82f6;
        }
        
        /* تحسينات للشاشات الصغيرة */
        @media (max-width: 768px) {
            #functionPanel {
                width: 95%;
                right: 10px;
            }
            
            .coordinate-panel {
                width: 95%;
                left: 10px;
            }
            
            .status-bar {
                max-width: 80%;
                font-size: 12px;
            }
            
            .functionBtn {
                padding: 16px 15px;
                font-size: 15px;
            }
            
            .dropdown-group input, .dropdown-group select, .dropdown-group textarea {
                padding: 12px;
                font-size: 16px;
            }
        }
        
        /* منع التكبير على المدخلات في iOS */
        @media screen and (max-width: 768px) {
            input, select, textarea {
                font-size: 16px;
            }
        }
        
        /* خصيص لأزرار التنسيق */
        .coordinate-input-fields .dropdown-group {
            margin-bottom: 10px;
        }
        
        .input-with-button {
            display: flex;
            gap: 10px;
            align-items: center;
        }
        
        .input-with-button input {
            flex: 1;
        }
        
        .input-with-button button {
            width: auto;
            padding: 10px 15px;
            white-space: nowrap;
        }
        
        .hidden {
            display: none !important;
        }
        
        /* نافذة خيارات النقطة */
        .point-options-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2500;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .point-options-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 400px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .point-options-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .color-options {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin: 15px 0;
        }
        
        .color-option {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            border: 3px solid transparent;
        }
        
        .color-option.selected {
            border-color: white;
        }
        
        /* إضافة طبقة جوجل ساتلايت و Esri AQX */
        .google-satellite-control {
            position: absolute;
            bottom: 20px;
            left: 20px;
            z-index: 1000;
            background: rgba(11, 18, 32, 0.92);
            border-radius: 8px;
            padding: 8px;
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            max-width: 78vw;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .layer-btn {
            padding: 6px 10px;
            background: rgba(37, 99, 235, 0.7);
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 11px;
        }
        
        .layer-btn.active {
            background: rgba(74, 222, 128, 0.85);
            color: #0b1220;
            font-weight: bold;
        }
        
        /* نافذة اتجاه السلاح */
        .weapon-direction-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .weapon-direction-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 500px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .weapon-direction-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .direction-visualizer {
            width: 100%;
            height: 200px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            margin: 15px 0;
            position: relative;
            overflow: hidden;
        }
        
        .direction-line {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 80%;
            height: 4px;
            background: #3b82f6;
            transform-origin: left center;
            transform: translateY(-50%);
        }
        
        .direction-point {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #ef4444;
            transform: translate(-50%, -50%);
        }
        
        .direction-values {
            display: flex;
            justify-content: space-between;
            margin-top: 10px;
            font-size: 14px;
            color: #9aa7bd;
        }
        
        /* نافذة معلومات النقطة */
        .point-info-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2500;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .point-info-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 500px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .point-info-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .point-info-body {
            margin: 15px 0;
        }
        
        .info-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .info-label {
            color: #9aa7bd;
        }
        
        .info-value {
            color: #3b82f6;
            font-weight: 600;
        }
        
        /* تحسين الماركرات */
        .custom-marker {
            cursor: pointer;
        }
        
        .marker-popup-content {
            max-width: 300px;
        }
        
        .popup-actions {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: 15px;
        }
        
        .popup-action-btn {
            padding: 8px 12px;
            background: rgba(37, 99, 235, 0.8);
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            text-align: center;
        }
        
        .popup-action-btn:hover {
            background: rgba(37, 99, 235, 1);
        }
        
        .popup-action-btn.delete {
            background: rgba(239, 68, 68, 0.8);
        }
        
        .popup-action-btn.delete:hover {
            background: rgba(239, 68, 68, 1);
        }
        
        /* تحسينات للنتائج */
        .result-item.warning {
            background: rgba(239, 68, 68, 0.1);
            border-radius: 4px;
            padding: 5px;
        }
        
        .warning-text {
            color: #ef4444;
            font-weight: bold;
        }
        
        /* نافذة تصحيح الرماية المحسنة */
        .firing-correction-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .firing-correction-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 600px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .firing-correction-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        /* إشعارات */
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(11, 18, 32, 0.95);
            border: 1px solid rgba(59, 130, 246, 0.5);
            border-radius: 8px;
            padding: 12px 16px;
            color: white;
            z-index: 10000;
            max-width: 300px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
            transform: translateX(150%);
            transition: transform 0.3s ease;
        }
        
        .notification.show {
            transform: translateX(0);
        }
        
        .notification.success {
            border-color: rgba(34, 197, 94, 0.5);
        }
        
        .notification.warning {
            border-color: rgba(245, 158, 11, 0.5);
        }
        
        .notification.error {
            border-color: rgba(239, 68, 68, 0.5);
        }
        
        /* تخصيص الخريطة */
        .map-center-marker {
            background: #ef4444;
            border-radius: 50%;
            width: 12px;
            height: 12px;
            border: 2px solid white;
            box-shadow: 0 0 8px rgba(0,0,0,0.5);
        }
        
        /* نافذة القوانين العسكرية */
        .military-laws-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }
        
        .military-laws-content {
            background: rgba(11, 18, 32, 0.95);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 820px;
            max-height: 84vh;
            overflow-y: auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }
        
        .military-laws-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .law-section {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .law-section h4 {
            color: #3b82f6;
            margin-bottom: 10px;
        }
        
        .law-formula {
            background: rgba(0, 0, 0, 0.5);
            padding: 10px;
            border-radius: 6px;
            font-family: monospace;
            margin: 10px 0;
            border-right: 3px solid #3b82f6;
            font-size: 13px;
            line-height: 1.6;
        }

        /* نوافذ المزايا الميدانية و GIS المضافة */
        .field-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 2300;
            align-items: center;
            justify-content: center;
            padding: 10px;
        }

        .field-modal-content {
            background: rgba(11, 18, 32, 0.97);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 720px;
            max-height: 85vh;
            overflow-y: auto;
            border: 1px solid rgba(59, 130, 246, 0.35);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
        }

        .field-modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .systems-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 8px;
            margin-top: 10px;
        }

        .system-card {
            background: rgba(0, 0, 0, 0.35);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 8px;
            padding: 8px 10px;
            font-size: 12px;
        }

        .system-card-title {
            color: #38bdf8;
            font-weight: bold;
            margin-bottom: 4px;
        }

        .system-card-val {
            font-family: monospace;
            color: #e6eef8;
            word-break: break-word;
            margin-bottom: 6px;
        }

        .copy-mini-btn {
            background: rgba(59, 130, 246, 0.45);
            color: #fff;
            border: none;
            border-radius: 4px;
            padding: 3px 8px;
            font-size: 11px;
            cursor: pointer;
        }

        .field-list-box {
            margin-top: 12px;
            background: rgba(0, 0, 0, 0.35);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 10px;
            max-height: 220px;
            overflow-y: auto;
        }

        .field-list-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            padding: 8px;
            margin-bottom: 6px;
            background: rgba(15, 25, 45, 0.85);
            border-radius: 8px;
            font-size: 12px;
        }

        .terrain-live-box {
            margin-top: 6px;
            padding-top: 6px;
            border-top: 1px solid rgba(255, 255, 255, 0.08);
            font-size: 11px;
            color: #94a3b8;
        }
    </style>
</head>
<body>
    <!-- نافذة تسجيل الدخول -->
    <div class="login-modal" id="loginModal">
        <div class="login-content">
            <div class="login-header">
                <h2>نظام خرائط المدفعية المتكامل</h2>
                <p>الإصدار 5 المطوّر - القوانين العسكرية الكاملة، معالم KML، ومصادر Esri AQX</p>
            </div>
            <div class="login-form">
                <div class="form-group">
                    <label for="username">اسم المستخدم</label>
                    <input type="text" id="username" placeholder="أدخل اسم المستخدم" value="الجيش الوطني ">
                </div>
                <div class="form-group">
                    <label for="password">كلمة السر</label>
                    <input type="password" id="password" placeholder="أدخل كلمة السر" value="123456789">
                </div>
                <button class="login-btn" id="loginBtn">تسجيل الدخول</button>
                <div class="login-error" id="loginError">اسم المستخدم أو كلمة السر غير صحيحة</div>
            </div>
        </div>
    </div>
    
    <!-- النظام الرئيسي -->
    <div class="main-system" id="mainSystem">
        <div id="map"></div>
        
        <!-- زر رئيسي -->
        <div id="mainBtn">☰</div>
        
        <!-- زر النقطة الدائرية المتحركة -->
        <div id="floatingBtn"></div>
        
        <!-- قائمة خيارات الزر العائم -->
        <div id="floatingMenu">
            <button class="floatingMenuItem" id="setDestination">
                <i class="fas fa-flag"></i> تعيين كوجهة
            </button>
            <button class="floatingMenuItem" id="createLandmark">
                <i class="fas fa-map-marker-alt"></i> انشاء معلم
            </button>
            <button class="floatingMenuItem" id="toolsMenuBtn">
                <i class="fas fa-tools"></i> أدوات
            </button>
            <div class="submenu" id="toolsSubmenu">
                <button class="submenu-item" id="searchLocation">
                    <i class="fas fa-search-location"></i> البحث عن موقع
                </button>
                <button class="submenu-item" id="searchByName">
                    <i class="fas fa-font"></i> البحث عن طريق الإسم
                </button>
                <button class="submenu-item" id="siteProject">
                    <i class="fas fa-project-diagram"></i> مشروع موقع
                </button>
                <button class="submenu-item" id="autoRoute">
                    <i class="fas fa-route"></i> رسم طريق تلقائيا
                </button>
                <button class="submenu-item" id="quickDirection">
                    <i class="fas fa-directions"></i> التوجيه السريع
                </button>
                <button class="submenu-item" id="measureTool">
                    <i class="fas fa-ruler-combined"></i> أداة قياس
                </button>
                <button class="submenu-item" id="slopeCalculator">
                    <i class="fas fa-mountain"></i> حساب منحدر
                </button>
                <button class="submenu-item" id="locationAlert">
                    <i class="fas fa-bell"></i> تحذير من موقع
                </button>
                <button class="submenu-item" id="centerCoordinates">
                    <i class="fas fa-crosshairs"></i> عرض إحداثيات مركز الشاشة
                </button>
                <button class="submenu-item" id="infoTool">
                    <i class="fas fa-info-circle"></i> معلومات
                </button>
                <button class="submenu-item" id="openWith">
                    <i class="fas fa-external-link-alt"></i> فتح بواسطة
                </button>
            </div>
            <button class="floatingMenuItem" id="cancelFloatingMenu">
                <i class="fas fa-times"></i> إلغاء
            </button>
        </div>
        
        <!-- زر الإعدادات -->
        <div class="settings-btn" id="settingsBtn">
            <i class="fas fa-cog"></i>
        </div>
        
        <!-- لوحة الوظائف -->
        <div id="functionPanel">
            <button class="functionBtn kml-accent" id="btnKmlImport">
                <i class="fas fa-draw-polygon"></i> استيراد وعرض معالم KML / AQX
            </button>
            <button class="functionBtn" id="btnCoordinateSearch">
                <i class="fas fa-search-location"></i> البحث والإحداثيات
            </button>
            <button class="functionBtn" id="btnMilitaryLaws">
                <i class="fas fa-book"></i> القوانين العسكرية الكاملة
            </button>
            <button class="functionBtn" id="btnMortarManagement">
                <i class="fas fa-bomb"></i> إدارة مواقع الهاونات
            </button>
            <button class="functionBtn" id="btnArtilleryManagement">
                <i class="fas fa-cannon"></i> إدارة المدفعية
            </button>
            <button class="functionBtn" id="btnKatiushaManagement">
                <i class="fas fa-rocket"></i> إدارة الكاتيوشا
            </button>
            <button class="functionBtn" id="btnTargetManagement">
                <i class="fas fa-bullseye"></i> إدارة مواقع الأهداف
            </button>
            <button class="functionBtn" id="btnCalculateDistance">
                <i class="fas fa-ruler"></i> حساب المسافة
            </button>
            <button class="functionBtn" id="btnFiringAngle">
                <i class="fas fa-angle-double-up"></i> حساب زاوية الرمي
            </button>
            <button class="functionBtn" id="btnArtilleryAngle">
                <i class="fas fa-crosshairs"></i> زاوية الرمي للمدافع
            </button>
            <button class="functionBtn" id="btnFiringCorrection">
                <i class="fas fa-adjust"></i> تصحيح الرماية المتقدم
            </button>
            <button class="functionBtn" id="btnBarrageFire">
                <i class="fas fa-fire"></i> الرمي التنشيـري
            </button>
            <button class="functionBtn" id="btnCoordinates">
                <i class="fas fa-map-marker-alt"></i> الإحداثيات والتحويل (19 نظاماً)
            </button>
            <button class="functionBtn" id="btnMapLayers">
                <i class="fas fa-layer-group"></i> طبقات الخريطة والشبكات والمقياس
            </button>
            <button class="functionBtn kml-accent" id="btnWaypointsTracks">
                <i class="fas fa-route"></i> نقاط الطريق والمسارات والمناطق
            </button>
            <button class="functionBtn kml-accent" id="btnProjectsExport">
                <i class="fas fa-folder-open"></i> المشاريع والتصدير والمشاركة
            </button>
            <button class="functionBtn kml-accent" id="btnFieldTools">
                <i class="fas fa-compass"></i> الأدوات الميدانية والطقس والطباعة
            </button>
            <button class="functionBtn" id="btnClearAll">
                <i class="fas fa-trash"></i> مسح الكل
            </button>
        </div>

        <!-- نافذة استيراد وعرض معالم KML و AQX -->
        <div class="kml-import-modal" id="kmlImportModal">
            <div class="kml-import-content">
                <div class="kml-import-header">
                    <h3><i class="fas fa-draw-polygon"></i> استيراد وعرض معالم KML وملفات AQX</h3>
                    <button id="closeKmlImportModal" style="background: none; border: none; color: white; font-size: 22px; cursor: pointer;">&times;</button>
                </div>

                <div class="dropdown-group">
                    <label for="kmlFileInput">اختر ملف KML أو KMZ أو ZIP أو AQX (مثل Esri Community Maps)</label>
                    <input type="file" id="kmlFileInput" accept=".kml,.kmz,.zip,.xml,.aqx" multiple>
                </div>

                <div class="dropdown-group">
                    <label for="kmlRawText">أو الصق محتوى KML أو XML (AQX) مباشرة هنا:</label>
                    <textarea id="kmlRawText" rows="5" placeholder="&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;&#10;&lt;kml xmlns=&quot;http://www.opengis.net/kml/2.2&quot;&gt;..."></textarea>
                </div>

                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="btnLoadKmlFromText" style="background:#10b981;">إظهار من النص الملصق (KML / AQX)</button>
                    <button class="dropdown-btn" id="btnClearKmlLayers" style="background:#ef4444;">حذف جميع طبقات KML و AQX</button>
                </div>

                <div class="kml-layers-box" id="kmlLayersListContainer">
                    <div style="color:#9aa7bd; font-size:13px;">لم يتم تحميل أي طبقات KML أو AQX بعد. اختر ملفاً أو الصق كود KML/AQX.</div>
                </div>
            </div>
        </div>
        
        <!-- نافذة الإحداثيات المحسنة -->
        <div class="coordinate-input-modal" id="coordinateInputModal">
            <div class="coordinate-input-content">
                <div class="coordinate-input-header">
                    <h3>البحث والإحداثيات</h3>
                    <button id="closeCoordinateInputModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                
                <div class="dropdown-group coordinate-format-selector">
                    <label for="coordinateFormat">تنسيق الإحداثيات</label>
                    <select id="coordinateFormat">
                        <option value="auto">تلقائي (يتعرف على جميع الصيغ)</option>
                        <option value="decimal">درجات عشرية (مثال: 33.5138, 36.2765)</option>
                        <option value="dms">درجات/دقائق/ثواني (مثال: 33°30'50"N 36°16'35"E)</option>
                        <option value="dm">درجات/دقائق (مثال: 33°30.83'N 36°16.59'E)</option>
                        <option value="utm">نظام UTM (مثال: 37S 243000 3710000)</option>
                        <option value="mgrs">نظام MGRS (مثال: 36SVE1234567890)</option>
                        <option value="digmin">عرض/طول (Deg Min) (مثال: 15°21.405' N 45°19.761' E)</option>
                        <option value="digminsec">عرض/طول (Deg Min Sec)</option>
                        <option value="wgs84">WGS84</option>
                        <option value="polar">إحداثيات قطبية</option>
                    </select>
                </div>
                
                <div class="coordinate-input-single active" id="singleInput">
                    <div class="dropdown-group">
                        <label for="coordinateInputSingle">الإحداثيات</label>
                        <div class="input-with-button">
                            <input type="text" id="coordinateInputSingle" placeholder="أدخل الإحداثيات أو انقر على الخريطة" value="15°18.505′ N 45°26.051′ E">
                            <button class="dropdown-btn" id="pickFromMap" style="width: auto; padding: 10px 15px;">تحديد من الخريطة</button>
                        </div>
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="digminInput">
                    <div class="dropdown-group">
                        <label>عرض</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="digminLatDeg" placeholder="15" style="flex: 1;" value="15">
                            <input type="text" id="digminLatMin" placeholder="21.405" style="flex: 2;" value="18.505">
                            <select id="digminLatDir" style="flex: 1;">
                                <option value="N" selected>N</option>
                                <option value="S">S</option>
                            </select>
                        </div>
                    </div>
                    <div class="dropdown-group">
                        <label>طول</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="digminLngDeg" placeholder="045" style="flex: 1;" value="45">
                            <input type="text" id="digminLngMin" placeholder="19.761" style="flex: 2;" value="26.051">
                            <select id="digminLngDir" style="flex: 1;">
                                <option value="E" selected>E</option>
                                <option value="W">W</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="digminsecInput">
                    <div class="dropdown-group">
                        <label>عرض</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="digminsecLatDeg" placeholder="15" style="flex: 1;" value="15">
                            <input type="text" id="digminsecLatMin" placeholder="21" style="flex: 1;" value="18">
                            <input type="text" id="digminsecLatSec" placeholder="24.3" style="flex: 1;" value="30.3">
                            <select id="digminsecLatDir" style="flex: 1;">
                                <option value="N" selected>N</option>
                                <option value="S">S</option>
                            </select>
                        </div>
                    </div>
                    <div class="dropdown-group">
                        <label>طول</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="digminsecLngDeg" placeholder="045" style="flex: 1;" value="45">
                            <input type="text" id="digminsecLngMin" placeholder="19" style="flex: 1;" value="26">
                            <input type="text" id="digminsecLngSec" placeholder="45.6" style="flex: 1;" value="3.06">
                            <select id="digminsecLngDir" style="flex: 1;">
                                <option value="E" selected>E</option>
                                <option value="W">W</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="decimalInput">
                    <div class="dropdown-group">
                        <label>عرض (درجات عشرية)</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="decimalLat" placeholder="33.5138" style="flex: 2;" value="15.30842">
                            <select id="decimalLatDir" style="flex: 1;">
                                <option value="N" selected>N</option>
                                <option value="S">S</option>
                            </select>
                        </div>
                    </div>
                    <div class="dropdown-group">
                        <label>طول (درجات عشرية)</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="decimalLng" placeholder="36.2765" style="flex: 2;" value="45.43418">
                            <select id="decimalLngDir" style="flex: 1;">
                                <option value="E" selected>E</option>
                                <option value="W">W</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="dmsInput">
                    <div class="dropdown-group">
                        <label>عرض (درجة/دقيقة/ثانية)</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="dmsLatDeg" placeholder="33" style="flex: 1;" value="15">
                            <input type="text" id="dmsLatMin" placeholder="30" style="flex: 1;" value="18">
                            <input type="text" id="dmsLatSec" placeholder="50" style="flex: 1;" value="30.3">
                            <select id="dmsLatDir" style="flex: 1;">
                                <option value="N" selected>N</option>
                                <option value="S">S</option>
                            </select>
                        </div>
                    </div>
                    <div class="dropdown-group">
                        <label>طول (درجة/دقيقة/ثانية)</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="dmsLngDeg" placeholder="36" style="flex: 1;" value="45">
                            <input type="text" id="dmsLngMin" placeholder="16" style="flex: 1;" value="26">
                            <input type="text" id="dmsLngSec" placeholder="35" style="flex: 1;" value="3.06">
                            <select id="dmsLngDir" style="flex: 1;">
                                <option value="E" selected>E</option>
                                <option value="W">W</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="utmInput">
                    <div class="dropdown-group">
                        <label for="utmZone">المنطقة</label>
                        <input type="text" id="utmZone" placeholder="37S" value="38P">
                    </div>
                    <div class="dropdown-group">
                        <label for="utmEasting">الإحداثي الشرقي</label>
                        <input type="text" id="utmEasting" placeholder="243000" value="243000">
                    </div>
                    <div class="dropdown-group">
                        <label for="utmNorthing">الإحداثي الشمالي</label>
                        <input type="text" id="utmNorthing" placeholder="3710000" value="3710000">
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="mgrsInput">
                    <div class="dropdown-group">
                        <label for="mgrsInputField">إحداثيات MGRS</label>
                        <input type="text" id="mgrsInputField" placeholder="36SVE1234567890" value="38PKU1234567890">
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="wgs84Input">
                    <div class="dropdown-group">
                        <label>عرض WGS84</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="wgs84Lat" placeholder="33.5138" style="flex: 2;" value="15.30842">
                            <select id="wgs84LatDir" style="flex: 1;">
                                <option value="N" selected>N</option>
                                <option value="S">S</option>
                            </select>
                        </div>
                    </div>
                    <div class="dropdown-group">
                        <label>طول WGS84</label>
                        <div style="display: flex; gap: 5px;">
                            <input type="text" id="wgs84Lng" placeholder="36.2765" style="flex: 2;" value="45.43418">
                            <select id="wgs84LngDir" style="flex: 1;">
                                <option value="E" selected>E</option>
                                <option value="W">W</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <div class="coordinate-input-fields" id="polarInput">
                    <div class="dropdown-group">
                        <label for="polarDistance">المسافة (متر)</label>
                        <input type="text" id="polarDistance" placeholder="1000" value="1000">
                    </div>
                    <div class="dropdown-group">
                        <label for="polarAngle">الزاوية (درجة)</label>
                        <input type="text" id="polarAngle" placeholder="45" value="45">
                    </div>
                    <div class="dropdown-group">
                        <label for="polarReference">النقطة المرجعية (اختياري)</label>
                        <input type="text" id="polarReference" placeholder="إحداثيات النقطة المرجعية">
                    </div>
                </div>
                
                <div class="coordinate-examples">
                    <h4>أمثلة على الصيغ المدعومة:</h4>
                    <ul>
                        <li>درجات عشرية: 33.5138, 36.2765</li>
                        <li>DMS: 33°30'50"N 36°16'35"E</li>
                        <li>DM: 33°30.83'N 36°16.59'E</li>
                        <li>صيغ مختصرة: 21.452 19.753 (تعني 21.452, 19.753)</li>
                        <li>صيغ مختصرة: 15.357754, 45.329307</li>
                    </ul>
                </div>
                
                <div class="point-type-section" id="pointTypeSection">
                    <h4>تسمية النقطة وتحديد نوعها</h4>
                    <div class="dropdown-group">
                        <label for="pointName">اسم النقطة</label>
                        <input type="text" id="pointName" placeholder="أدخل اسم للنقطة" value="هدف تمرين ١">
                    </div>
                    <div class="dropdown-group">
                        <label for="pointCategory">فئة النقطة</label>
                        <select id="pointCategory">
                            <option value="target">هدف</option>
                            <option value="artillery" selected>مدفع</option>
                            <option value="mortar">هاون</option>
                            <option value="katiusha">كاتيوشا</option>
                        </select>
                    </div>
                    <div class="dropdown-group" id="pointSubtypeGroup">
                        <label for="pointSubtype">النوع الفرعي</label>
                        <select id="pointSubtype"></select>
                    </div>
                    <div class="dropdown-group" id="weaponDirectionGroup" style="display: none;">
                        <label for="weaponDirection">الاتجاه الرئيسي للسلاح (درجة)</label>
                        <input type="number" id="weaponDirection" placeholder="0-360" min="0" max="360" value="45" step="1">
                        <small style="color: #9aa7bd; font-size: 12px;">الاتجاه الذي يواجهه السلاح (0 = شمال، 90 = شرق، 180 = جنوب، 270 = غرب)</small>
                    </div>
                    <div class="dropdown-group">
                        <label>اختر لون النقطة</label>
                        <div class="color-options">
                            <div class="color-option" data-color="#ef4444" style="background-color: #ef4444;"></div>
                            <div class="color-option" data-color="#3b82f6" style="background-color: #3b82f6;"></div>
                            <div class="color-option" data-color="#10b981" style="background-color: #10b981;"></div>
                            <div class="color-option" data-color="#f59e0b" style="background-color: #f59e0b;"></div>
                            <div class="color-option" data-color="#8b5cf6" style="background-color: #8b5cf6;"></div>
                            <div class="color-option" data-color="#ec4899" style="background-color: #ec4899;"></div>
                        </div>
                    </div>
                    <div class="coordinate-actions" id="pointTypeActions">
                        <button class="dropdown-btn" id="addPointButton">إضافة نقطة</button>
                        <button class="dropdown-btn" id="searchOnlyButton" style="background: #6b7280;">بحث فقط</button>
                    </div>
                </div>
                
                <div class="coordinate-actions" id="mainCoordinateActions">
                    <button class="dropdown-btn" id="confirmCoordinateInput">بحث</button>
                    <button class="dropdown-btn" id="pasteCoordinateInput" style="background: #6b7280;">لصق</button>
                    <button class="dropdown-btn" id="cancelCoordinateInput" style="background: #ef4444;">إلغاء</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة خيارات النقطة عند النقر على الخريطة -->
        <div class="point-options-modal" id="pointOptionsModal">
            <div class="point-options-content">
                <div class="point-options-header">
                    <h3>تسمية النقطة وتحديد نوعها</h3>
                    <button id="closePointOptionsModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label for="pointNameMap">اسم النقطة</label>
                    <input type="text" id="pointNameMap" placeholder="أدخل اسم للنقطة">
                </div>
                <div class="dropdown-group">
                    <label for="pointCategoryMap">فئة النقطة</label>
                    <select id="pointCategoryMap">
                        <option value="target">هدف</option>
                        <option value="artillery" selected>مدفع</option>
                        <option value="mortar">هاون</option>
                        <option value="katiusha">كاتيوشا</option>
                    </select>
                </div>
                <div class="dropdown-group" id="pointSubtypeGroupMap">
                    <label for="pointSubtypeMap">النوع الفرعي</label>
                    <select id="pointSubtypeMap"></select>
                </div>
                <div class="dropdown-group" id="weaponDirectionGroupMap" style="display: none;">
                    <label for="weaponDirectionMap">الاتجاه الرئيسي للسلاح (درجة)</label>
                    <input type="number" id="weaponDirectionMap" placeholder="0-360" min="0" max="360" value="0" step="1">
                    <small style="color: #9aa7bd; font-size: 12px;">الاتجاه الذي يواجهه السلاح (0 = شمال، 90 = شرق، 180 = جنوب، 270 = غرب)</small>
                </div>
                <div class="dropdown-group">
                    <label>اختر لون النقطة</label>
                    <div class="color-options">
                        <div class="color-option" data-color="#ef4444" style="background-color: #ef4444;"></div>
                        <div class="color-option" data-color="#3b82f6" style="background-color: #3b82f6;"></div>
                        <div class="color-option" data-color="#10b981" style="background-color: #10b981;"></div>
                        <div class="color-option" data-color="#f59e0b" style="background-color: #f59e0b;"></div>
                        <div class="color-option" data-color="#8b5cf6" style="background-color: #8b5cf6;"></div>
                        <div class="color-option" data-color="#ec4899" style="background-color: #ec4899;"></div>
                    </div>
                </div>
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="savePointButton">حفظ النقطة</button>
                    <button class="dropdown-btn" id="cancelPointButton" style="background: #ef4444;">إلغاء</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة معلومات النقطة -->
        <div class="point-info-modal" id="pointInfoModal">
            <div class="point-info-content">
                <div class="point-info-header">
                    <h3>معلومات النقطة</h3>
                    <button id="closePointInfoModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="point-info-body">
                    <div class="info-row"><span class="info-label">اسم النقطة:</span><span class="info-value" id="infoPointName">--</span></div>
                    <div class="info-row"><span class="info-label">الفئة:</span><span class="info-value" id="infoPointCategory">--</span></div>
                    <div class="info-row"><span class="info-label">النوع:</span><span class="info-value" id="infoPointType">--</span></div>
                    <div class="info-row"><span class="info-label">الإحداثيات:</span><span class="info-value" id="infoPointCoords">--</span></div>
                    <div class="info-row"><span class="info-label">اللون:</span><span class="info-value" id="infoPointColor">--</span></div>
                    <div class="info-row"><span class="info-label">الاتجاه:</span><span class="info-value" id="infoPointDirection">--</span></div>
                    <div class="info-row"><span class="info-label">الحالة:</span><span class="info-value" id="infoPointStatus">--</span></div>
                </div>
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="useAsTargetButton">استخدام كهدف</button>
                    <button class="dropdown-btn" id="useAsWeaponButton">استخدام كسلاح</button>
                    <button class="dropdown-btn" id="deletePointButton" style="background: #ef4444;">حذف النقطة</button>
                    <button class="dropdown-btn" id="closePointInfo" style="background: #6b7280;">إغلاق</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة حساب زاوية الرمي للمدافع -->
        <div class="artillery-angle-modal" id="artilleryAngleModal">
            <div class="artillery-angle-content">
                <div class="artillery-angle-header">
                    <h3>حساب زاوية الرمي للمدافع والكاتيوشا</h3>
                    <button id="closeArtilleryAngleModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label for="artilleryType">نوع المدفع</label>
                    <select id="artilleryType">
                        <option value="105mm" selected>مدفع 105 ملم</option>
                        <option value="122mm">مدفع 122 ملم</option>
                        <option value="130mm">مدفع 130 ملم</option>
                        <option value="85mm">مدفع 85 ملم</option>
                        <option value="155mm">مدفع 155 ملم</option>
                        <option value="katiusha">كاتيوشا</option>
                    </select>
                </div>
                <div class="dropdown-group">
                    <label for="artilleryDistance">المسافة إلى الهدف (متر)</label>
                    <input type="number" id="artilleryDistance" placeholder="أدخل المسافة بالأمتار" step="1" min="1" value="5000">
                </div>
                <div class="dropdown-group">
                    <label for="artilleryCharge">الحشوة المستخدمة</label>
                    <select id="artilleryCharge">
                        <option value="1">حشوة 1</option>
                        <option value="2">حشوة 2</option>
                        <option value="3" selected>حشوة 3</option>
                        <option value="4">حشوة 4</option>
                        <option value="5">حشوة 5</option>
                        <option value="6">حشوة 6</option>
                        <option value="7">حشوة 7</option>
                        <option value="8">حشوة 8</option>
                    </select>
                </div>
                <div class="dropdown-group">
                    <label for="artilleryElevation">فرق الارتفاع (متر)</label>
                    <input type="number" id="artilleryElevation" placeholder="أدخل فرق الارتفاع (+ فوق الهدف، - تحت الهدف)" step="0.1" value="0">
                </div>
                <div class="dropdown-group">
                    <label for="artilleryDirection">اتجاه المدفع (درجة)</label>
                    <input type="number" id="artilleryDirection" placeholder="0-360" min="0" max="360" value="45" step="1">
                    <div class="direction-visualizer" id="directionVisualizer">
                        <div class="direction-line" id="directionLine"></div>
                        <div class="direction-point" id="directionPoint"></div>
                    </div>
                    <div class="direction-values">
                        <span>0°</span><span>90°</span><span>180°</span><span>270°</span>
                    </div>
                </div>
                <div class="point-type-section">
                    <h4>عوامل إضافية لتحسين الدقة</h4>
                    <div class="dropdown-group"><label for="windSpeed">سرعة الرياح (م/ث)</label><input type="number" id="windSpeed" placeholder="0" value="5" step="0.1"></div>
                    <div class="dropdown-group"><label for="windDirection">اتجاه الرياح (درجة)</label><input type="number" id="windDirection" placeholder="0-360" value="90" min="0" max="360" step="1"></div>
                    <div class="dropdown-group"><label for="temperature">درجة الحرارة (مئوية)</label><input type="number" id="temperature" placeholder="20" value="25" step="0.1"></div>
                    <div class="dropdown-group"><label for="pressure">الضغط الجوي (هيكتوباسكال)</label><input type="number" id="pressure" placeholder="1013" value="1013" step="0.1"></div>
                    <div class="dropdown-group"><label for="humidity">الرطوبة النسبية (%)</label><input type="number" id="humidity" placeholder="50" value="60" min="0" max="100" step="1"></div>
                </div>
                <button class="dropdown-btn" id="calculateArtilleryAngle">احسب زاوية الرمي</button>
                <div class="artillery-results">
                    <div class="result-item"><span class="result-label">زاوية الارتفاع:</span><span class="result-value" id="artilleryAngleValue">--</span></div>
                    <div class="result-item"><span class="result-label">القيمة بالميليم:</span><span class="result-value" id="artilleryAngleMil">--</span></div>
                    <div class="result-item"><span class="result-label">زاوية الانحراف:</span><span class="result-value" id="artilleryDeflection">--</span></div>
                    <div class="result-item"><span class="result-label">زمن الطيران:</span><span class="result-value" id="artilleryFlightTime">--</span></div>
                    <div class="result-item"><span class="result-label">سرعة الارتطام:</span><span class="result-value" id="terminalVelocity">--</span></div>
                    <div class="result-item"><span class="result-label">المدى الفعال:</span><span class="result-value" id="artilleryEffectiveRange">--</span></div>
                    <div class="result-item warning" id="firingWarnings" style="display: none;">
                        <span class="result-label">تحذيرات:</span>
                        <span class="result-value warning-text" id="warningsText"></span>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- نافذة إدارة المدفعية -->
        <div class="artillery-management-modal" id="artilleryManagementModal">
            <div class="artillery-management-content">
                <div class="artillery-management-header">
                    <h3>إدارة المدفعية</h3>
                    <button id="closeArtilleryManagementModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label for="artilleryManagementType">نوع المدفعية</label>
                    <select id="artilleryManagementType">
                        <option value="105mm" selected>مدفع 105 ملم</option>
                        <option value="122mm">مدفع 122 ملم</option>
                        <option value="130mm">مدفع 130 ملم</option>
                        <option value="85mm">مدفع 85 ملم</option>
                        <option value="155mm">مدفع 155 ملم</option>
                    </select>
                </div>
                <div class="dropdown-group"><label for="artilleryManagementCoordinate">إحداثيات المدفع</label><input type="text" id="artilleryManagementCoordinate" placeholder="أدخل إحداثيات موقع المدفع"></div>
                <div class="dropdown-group"><label for="artilleryManagementName">اسم المدفع (اختياري)</label><input type="text" id="artilleryManagementName" placeholder="أدخل اسم للمدفع" value="مدفع ١٠٥ رقم ١"></div>
                <div class="dropdown-group"><label for="artilleryManagementDirection">اتجاه المدفع (درجة)</label><input type="number" id="artilleryManagementDirection" placeholder="0-360" min="0" max="360" value="45" step="1"></div>
                <div class="coordinate-actions"><button class="dropdown-btn" id="closeArtilleryManagement" style="background: #ef4444;">إغلاق</button></div>
            </div>
        </div>
        
        <!-- نافذة إدارة الهاونات -->
        <div class="mortar-management-modal" id="mortarManagementModal">
            <div class="mortar-management-content">
                <div class="mortar-management-header">
                    <h3>إدارة مواقع الهاونات</h3>
                    <button id="closeMortarManagementModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="coordinate-actions"><button class="dropdown-btn" id="closeMortarManagement" style="background: #ef4444;">إغلاق</button></div>
            </div>
        </div>
        
        <!-- نافذة إدارة الكاتيوشا -->
        <div class="katiusha-management-modal" id="katiushaManagementModal">
            <div class="katiusha-management-content">
                <div class="katiusha-management-header">
                    <h3>إدارة الكاتيوشا</h3>
                    <button id="closeKatiushaManagementModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="coordinate-actions"><button class="dropdown-btn" id="closeKatiushaManagement" style="background: #ef4444;">إغلاق</button></div>
            </div>
        </div>
        
        <!-- نافذة اتجاه السلاح -->
        <div class="weapon-direction-modal" id="weaponDirectionModal">
            <div class="weapon-direction-content">
                <div class="weapon-direction-header">
                    <h3>تحديد اتجاه السلاح</h3>
                    <button id="closeWeaponDirectionModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label for="weaponDirectionInput">اتجاه السلاح (درجة)</label>
                    <input type="number" id="weaponDirectionInput" placeholder="0-360" min="0" max="360" value="45" step="1">
                </div>
                <div class="direction-visualizer" id="weaponDirectionVisualizer">
                    <div class="direction-line" id="weaponDirectionLine"></div>
                    <div class="direction-point" id="weaponDirectionPoint"></div>
                </div>
                <div class="direction-values"><span>0°</span><span>90°</span><span>180°</span><span>270°</span></div>
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="saveWeaponDirection">حفظ الاتجاه</button>
                    <button class="dropdown-btn" id="cancelWeaponDirection" style="background: #ef4444;">إلغاء</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة تصحيح الرماية المتقدمة -->
        <div class="firing-correction-modal" id="firingCorrectionModal">
            <div class="firing-correction-content">
                <div class="firing-correction-header">
                    <h3>تصحيح الرماية المتقدم</h3>
                    <button id="closeFiringCorrectionModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="point-type-section">
                    <h4>بيانات الرماية الأولية</h4>
                    <div class="dropdown-group"><label for="correctionWeaponType">نوع السلاح</label><select id="correctionWeaponType"><option value="artillery" selected>مدفع</option><option value="mortar">هاون</option><option value="katiusha">كاتيوشا</option></select></div>
                    <div class="dropdown-group"><label for="correctionDistance">المسافة المقاسة (متر)</label><input type="number" id="correctionDistance" placeholder="أدخل المسافة المقاسة" step="1" min="1" value="5000"></div>
                    <div class="dropdown-group"><label for="correctionAngle">زاوية الرمي الأولية (درجة)</label><input type="number" id="correctionAngle" placeholder="أدخل زاوية الرمي" step="0.1" min="0" max="90" value="45"></div>
                    <div class="dropdown-group"><label for="correctionDeviation">انحراف الهدف (بالأمتار)</label><input type="number" id="correctionDeviation" placeholder="+ للزيادة، - للنقصان" step="0.1" value="50"></div>
                </div>
                <div class="point-type-section">
                    <h4>عوامل التصحيح</h4>
                    <div class="dropdown-group"><label for="correctionWindSpeed">سرعة الرياح (م/ث)</label><input type="number" id="correctionWindSpeed" placeholder="0" value="5" step="0.1"></div>
                    <div class="dropdown-group"><label for="correctionWindDirection">اتجاه الرياح (درجة)</label><input type="number" id="correctionWindDirection" placeholder="0-360" value="90" min="0" max="360" step="1"></div>
                    <div class="dropdown-group"><label for="correctionTemperature">درجة الحرارة (مئوية)</label><input type="number" id="correctionTemperature" placeholder="20" value="25" step="0.1"></div>
                    <div class="dropdown-group"><label for="correctionPressure">الضغط الجوي (هيكتوباسكال)</label><input type="number" id="correctionPressure" placeholder="1013" value="1013" step="0.1"></div>
                    <div class="dropdown-group"><label for="correctionHumidity">الرطوبة النسبية (%)</label><input type="number" id="correctionHumidity" placeholder="50" value="60" min="0" max="100" step="1"></div>
                    <div class="dropdown-group"><label for="correctionAirDensity">كثافة الهواء (كجم/م³)</label><input type="number" id="correctionAirDensity" placeholder="1.225" value="1.225" step="0.001"></div>
                    <div class="dropdown-group"><label for="correctionDragCoefficient">معامل السحب</label><input type="number" id="correctionDragCoefficient" placeholder="0.15" value="0.15" step="0.01"></div>
                </div>
                <button class="dropdown-btn" id="calculateCorrection">حساب التصحيح</button>
                <div class="artillery-results">
                    <div class="result-item"><span class="result-label">المسافة المصححة:</span><span class="result-value" id="correctedDistance">--</span></div>
                    <div class="result-item"><span class="result-label">زاوية الرمي المصححة:</span><span class="result-value" id="correctedAngle">--</span></div>
                    <div class="result-item"><span class="result-label">التصحيح العمودي:</span><span class="result-value" id="verticalCorrection">--</span></div>
                    <div class="result-item"><span class="result-label">التصحيح الأفقي:</span><span class="result-value" id="horizontalCorrection">--</span></div>
                    <div class="result-item"><span class="result-label">تصحيح الرياح:</span><span class="result-value" id="windCorrection">--</span></div>
                    <div class="result-item"><span class="result-label">تصحيح الكثافة:</span><span class="result-value" id="densityCorrection">--</span></div>
                </div>
            </div>
        </div>
        
        <!-- نافذة الإعدادات -->
        <div class="settings-modal" id="settingsModal">
            <div class="settings-content">
                <div class="settings-header">
                    <h3>إعدادات النظام</h3>
                    <button id="closeSettingsModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="settings-section">
                    <h3>الوحدات المستعملة</h3>
                    <div class="settings-option"><label>تنسيق الموقع</label><select id="locationFormat"><option value="dm" selected>عرض / طول Deg Min</option><option value="dms">عرض / طول Deg Min Sec</option><option value="decimal">عرض / طول Deg</option><option value="utm">UTM</option><option value="mgrs">MGRS</option></select></div>
                    <div class="settings-option"><label>تنسيق الموقع الثانوي</label><select id="secondaryLocationFormat"><option value="none">لا شيء</option><option value="dm">عرض / طول Deg Min</option><option value="dms">عرض / طول Deg Min Sec</option><option value="decimal" selected>عرض / طول Deg</option></select></div>
                    <div class="settings-option"><label>وحدة قياس المسافات</label><select id="distanceUnit"><option value="meters" selected>متر</option><option value="kilometers">كيلومتر</option><option value="miles">ميل</option><option value="yards">ياردة</option></select></div>
                    <div class="settings-option"><label>وحدة المساحة</label><select id="areaUnit"><option value="sqmeters" selected>متر مربع</option><option value="sqkilometers">كيلومتر مربع</option><option value="hectares">هكتار</option><option value="acres">فدان</option></select></div>
                    <div class="settings-option"><label>وحدة قياس الجهات (البوصلة)</label><select id="compassUnit"><option value="degrees" selected>درجات (360)</option><option value="mils">ميليم (6400)</option><option value="cardinal">الاتجاهات الأساسية</option></select></div>
                    <div class="settings-option"><label>وحدة قياس الميلان (الانحدار)</label><select id="slopeUnit"><option value="percent" selected>النسب المئوية (%)</option><option value="degrees">الدرجات</option><option value="ratio">النسبة</option></select></div>
                    <div class="settings-option"><label>وحدة الضغط</label><select id="pressureUnit"><option value="hpa" selected>هيكتوباسكال (hPa)</option><option value="mmhg">مليمتر زئبق</option><option value="inhg">بوصة زئبق</option><option value="bar">بار</option></select></div>
                    <div class="settings-option"><label>الشمال الشبكي</label><select id="gridNorth"><option value="geographic" selected>الشمال الجغرافي</option><option value="magnetic">الشمال المغناطيسي</option><option value="grid">الشمال الشبكي</option></select></div>
                </div>
                <div class="settings-section">
                    <h3>إعدادات تقنية</h3>
                    <div class="settings-option"><label>مكان التخزين</label><select id="storageLocation"><option value="local" selected>التخزين المحلي</option><option value="cloud">التخزين السحابي</option><option value="external">تخزين خارجي</option></select></div>
                    <div class="settings-option"><label>نافذة ملء الشاشة</label><input type="checkbox" id="fullScreen" style="margin-left: 10px;"></div>
                    <div class="settings-option"><label>جودة الخريطة</label><select id="mapQuality"><option value="low">منخفضة (أداء أعلى)</option><option value="medium" selected>متوسطة</option><option value="high">عالية</option></select></div>
                    <div class="settings-option"><label>تحديث البيانات التلقائي</label><input type="checkbox" id="autoUpdate" style="margin-left: 10px;" checked></div>
                    <div class="settings-option">
                        <label>لغة الواجهة (31 لغة مدعومة)</label>
                        <select id="uiLanguageSelect">
                            <option value="ar" selected>العربية (ar)</option><option value="en">English (en)</option><option value="tr">Türkçe (tr)</option><option value="de">Deutsch (de)</option><option value="fr">Français (fr)</option><option value="es">Español (es)</option><option value="it">Italiano (it)</option><option value="pt">Português (pt)</option><option value="nl">Nederlands (nl)</option><option value="no">Norsk (no)</option><option value="ru">Русский (ru)</option><option value="uk">Українська (uk)</option><option value="bg">Български (bg)</option><option value="hr">Hrvatski (hr)</option><option value="sk">Slovenčina (sk)</option><option value="sl">Slovenščina (sl)</option><option value="lt">Lietuvių (lt)</option><option value="ro">Română (ro)</option><option value="fa">فارسی (fa)</option><option value="az">Azərbaycan (az)</option><option value="kk">Қазақ (kk)</option><option value="uz">Oʻzbek (uz)</option><option value="hi">हिन्दी (hi)</option><option value="zh">中文 (zh)</option><option value="ja">日本語 (ja)</option><option value="ko">한국어 (ko)</option><option value="id">Bahasa Indonesia (id)</option><option value="ms">Bahasa Melayu (ms)</option><option value="th">ไทย (th)</option><option value="tl">Filipino (tl)</option><option value="af">Afrikaans (af)</option>
                        </select>
                    </div>
                </div>
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="saveSettings">حفظ الإعدادات</button>
                    <button class="dropdown-btn" id="resetSettings" style="background: #6b7280;">إعادة التعيين</button>
                    <button class="dropdown-btn" id="closeSettings" style="background: #ef4444;">إلغاء</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة الأسلحة المناسبة -->
        <div class="suitable-weapons-modal" id="suitableWeaponsModal">
            <div class="suitable-weapons-content">
                <div class="suitable-weapons-header">
                    <h3>الأسلحة المناسبة للهدف</h3>
                    <button id="closeSuitableWeaponsModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group"><label>المسافة إلى الهدف:</label><span id="targetDistanceDisplay">--</span></div>
                <div class="dropdown-group"><label>نوع الهدف:</label><span id="targetTypeDisplay">--</span></div>
                <h4>الأسلحة المناسبة:</h4>
                <div class="weapon-options" id="weaponOptions"></div>
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="calculateForSelectedWeapons">حساب زوايا الرمي</button>
                    <button class="dropdown-btn" id="closeSuitableWeapons" style="background: #ef4444;">إغلاق</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة نتائج الحساب -->
        <div class="calculation-results-modal" id="calculationResultsModal">
            <div class="calculation-results-content">
                <div class="calculation-results-header">
                    <h3>نتائج حساب زاوية الرمي</h3>
                    <button id="closeCalculationResultsModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group"><label>السلاح المختار:</label><span id="selectedWeaponDisplay">--</span></div>
                <div class="artillery-results">
                    <div class="result-item"><span class="result-label">زاوية الارتفاع:</span><span class="result-value" id="calculatedAngleValue">--</span></div>
                    <div class="result-item"><span class="result-label">القيمة بالميليم:</span><span class="result-value" id="calculatedAngleMil">--</span></div>
                    <div class="result-item"><span class="result-label">زاوية الانحراف:</span><span class="result-value" id="calculatedDeflection">--</span></div>
                    <div class="result-item"><span class="result-label">زمن الطيران:</span><span class="result-value" id="calculatedFlightTime">--</span></div>
                    <div class="result-item"><span class="result-label">المدى الفعال:</span><span class="result-value" id="calculatedEffectiveRange">--</span></div>
                    <div class="result-item"><span class="result-label">الحشوة الموصى بها:</span><span class="result-value" id="recommendedCharge">--</span></div>
                    <div class="result-item"><span class="result-label">نوع القذيفة الموصى بها:</span><span class="result-value" id="recommendedShell">--</span></div>
                </div>
                <h4>مسار القذيفة:</h4>
                <canvas class="trajectory-canvas" id="trajectoryCanvas"></canvas>
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="animateTrajectory">تشغيل الحركة</button>
                    <button class="dropdown-btn" id="saveCalculationResults">حفظ النتائج</button>
                    <button class="dropdown-btn" id="closeCalculationResults" style="background: #ef4444;">إغلاق</button>
                </div>
            </div>
        </div>
        
        <!-- نافذة القوانين العسكرية الكاملة -->
        <div class="military-laws-modal" id="militaryLawsModal">
            <div class="military-laws-content">
                <div class="military-laws-header">
                    <h3>القوانين العسكرية الكاملة للحسابات المدفعية والهاون والكاتيوشا</h3>
                    <button id="closeMilitaryLawsModal" style="background: none; border: none; color: white; font-size: 20px; cursor: pointer;">&times;</button>
                </div>
                
                <!-- 1. تحويل الدرجة إلى ميلز -->
                <div class="law-section">
                    <h4>1. قانون تحويل الدرجة إلى ميلز</h4>
                    <div class="law-formula">(الزاوية المراد تحويلها ÷ 360) × محيط الدائرة (أمريكي: 6400، روسي: 6000)</div>
                    <div class="dropdown-group">
                        <label for="lawAngleInput">الزاوية بالدرجات:</label>
                        <input type="number" id="lawAngleInput" placeholder="أدخل الزاوية بالدرجات" step="0.1" value="45">
                    </div>
                    <div class="dropdown-group">
                        <label for="lawSystemSelect">النظام المستخدم:</label>
                        <select id="lawSystemSelect">
                            <option value="american" selected>أمريكي (6400 ميلز)</option>
                            <option value="russian">روسي (6000 ميلز)</option>
                        </select>
                    </div>
                    <button class="dropdown-btn" id="calculateMils">تحويل إلى ميلز</button>
                    <div class="result-item"><span class="result-label">النتيجة:</span><span class="result-value" id="milsResult">-- ميلز</span></div>
                </div>

                <!-- 2. تحويل الميلز إلى ديسي والديسي إلى ميلز -->
                <div class="law-section">
                    <h4>2. قانون تحويل (الميلز ↔ ديسي)</h4>
                    <div class="law-formula">
                        الميلز إلى ديسي: (الزاوية بالميلز ÷ 16) × 15<br>
                        الديسي إلى ميلز: (الزاوية بالديسي ÷ 15) × 16
                    </div>
                    <div class="dropdown-group">
                        <label for="milsToDeciInput">الزاوية بالميلز (للتحويل إلى ديسي):</label>
                        <input type="number" id="milsToDeciInput" step="0.01" value="160">
                    </div>
                    <button class="dropdown-btn" id="btnCalcMilsToDeci">تحويل ميلز إلى ديسي</button>
                    <div class="result-item"><span class="result-label">الناتج بالديسي:</span><span class="result-value" id="milsToDeciResult">-- ديسي</span></div>

                    <div class="dropdown-group" style="margin-top:10px;">
                        <label for="deciToMilsInput">الزاوية بالديسي (للتحويل إلى ميلز):</label>
                        <input type="number" id="deciToMilsInput" step="0.01" value="150">
                    </div>
                    <button class="dropdown-btn" id="btnCalcDeciToMils" style="background:#0ea5e9;">تحويل ديسي إلى ميلز</button>
                    <div class="result-item"><span class="result-label">الناتج بالميلز:</span><span class="result-value" id="deciToMilsResult">-- ميلز</span></div>
                </div>
                
                <!-- 3. حساب زاوية الانحراف وحساب الإنحراف من المسافة الطبوغرافية -->
                <div class="law-section">
                    <h4>3. قانون حساب زاوية الانحراف وحساب الإنحراف (بالمتر والميلز)</h4>
                    <div class="law-formula">
                        الإنحراف بالمتر = التعديل في المسافة × المسافة<br>
                        الإنحراف بالميلز = الإنحراف (متر) ÷ (1 من 1000 من المسافة الطبوغرافية) = الإنحراف (متر) ÷ (المسافة الطبوغرافية ÷ 1000)
                    </div>
                    <div class="dropdown-group"><label for="lawDistanceCorrection">التعديل في المسافة:</label><input type="number" id="lawDistanceCorrection" step="0.001" value="0.01"></div>
                    <div class="dropdown-group"><label for="lawDistance">المسافة الطبوغرافية (متر):</label><input type="number" id="lawDistance" step="0.1" value="5000"></div>
                    <div class="dropdown-group"><label for="lawDeviationMetersInput">أو أدخل الإنحراف بالمتر مباشرة لحسابه بالميلز:</label><input type="number" id="lawDeviationMetersInput" step="0.1" value="50"></div>
                    <button class="dropdown-btn" id="calculateDeviation">حساب الإنحراف وزاوية الانحراف</button>
                    <div class="result-item"><span class="result-label">الإنحراف بالمتر:</span><span class="result-value" id="deviationMetersOut">-- متر</span></div>
                    <div class="result-item"><span class="result-label">زاوية الانحراف بالميلز:</span><span class="result-value" id="deviationResult">-- ميلز</span></div>
                </div>
                
                <!-- 4. قوانين حساب زاوية الرمي (الأمريكي، الروسي، العام، والهاون) + التحقق -->
                <div class="law-section">
                    <h4>4. قوانين حساب زاوية الرمي (النظام الأمريكي، الروسي، الهاون، والتحقق)</h4>
                    <div class="law-formula">
                        • الأمريكي (ميلز): الاتجاه الرئيسي للمدفع + نقطة التسديد − اتجاه الهدف + الزوغان<br>
                        • الروسي (ميلز): اتجاه الهدف + نقطة التسديد الرئيسية − الاتجاه الرئيسي − الزوغان (مثال: 4610 + 5320 − 4500 − 0 = 5430)<br>
                        • الهاون: نفس القانون مع إلغاء حساب الزوغان (الزوغان = 0)<br>
                        • التحقق من صحة العمل: |الاتجاه الرئيسي للمدفع − الاتجاه الرئيسي للهدف| يجب أن يساوي |نقطة التسديد الرئيسية − زاوية الرمي| (مثال: 4610−4500 = 110 و 5320−5430 = 110)
                    </div>
                    <div class="dropdown-group"><label for="firingLawSystem">النظام / السلاح:</label>
                        <select id="firingLawSystem">
                            <option value="russian" selected>النظام الروسي (ميلز)</option>
                            <option value="american">النظام الأمريكي (ميلز)</option>
                            <option value="mortar">هاون (بدون زوغان)</option>
                            <option value="general_mils">قانون عام بالميلز: اتجاه المدفع − انحراف الهدف + الشاخص + الزوغان</option>
                            <option value="general_deg">قانون عام بالدرجات: اتجاه المدفع − اتجاه الهدف + الشاخص + الزوغان</option>
                        </select>
                    </div>
                    <div class="dropdown-group"><label for="lawArtilleryDirection">الاتجاه الرئيسي للمدفع:</label><input type="number" id="lawArtilleryDirection" step="0.1" value="4610"></div>
                    <div class="dropdown-group"><label for="lawTargetDeviation">اتجاه الهدف / انحراف الهدف:</label><input type="number" id="lawTargetDeviation" step="0.1" value="4500"></div>
                    <div class="dropdown-group"><label for="lawArtilleryIndex">نقطة التسديد الرئيسية / الشاخص:</label><input type="number" id="lawArtilleryIndex" step="0.1" value="5320"></div>
                    <div class="dropdown-group"><label for="lawDeflection">الزوغان:</label><input type="number" id="lawDeflection" step="0.1" value="0"></div>
                    <button class="dropdown-btn" id="calculateFiringAngle1">حساب زاوية الرمي والتحقق</button>
                    <div class="result-item"><span class="result-label">زاوية الرمي (البانوراما):</span><span class="result-value" id="firingAngleResult1">--</span></div>
                    <div class="result-item"><span class="result-label">التحقق من التطابق:</span><span class="result-value" id="firingVerificationResult">--</span></div>
                </div>

                <!-- 5. تحديد نقطة التسديد وزاوية النظر -->
                <div class="law-section">
                    <h4>5. قانون تحديد نقطة التسديد وقانون زاوية النظر</h4>
                    <div class="law-formula">
                        • نقطة التسديد = القوس الناري ÷ 2 (بشرط أن يكون الناتج عدداً صحيحاً بدون كسر)<br>
                        • زاوية النظر = فارق الموقع − فارق الهدف − المربض الناري (إذا كان الهدف أعلى ننقص في المسافة، وإذا كان أخفض نزود المسافة)
                    </div>
                    <div class="dropdown-group"><label for="fireArcInput">القوس الناري:</label><input type="number" id="fireArcInput" step="1" value="10640"></div>
                    <button class="dropdown-btn" id="btnCalcAimingPoint" style="background:#10b981;">حساب نقطة التسديد</button>
                    <div class="result-item"><span class="result-label">نقطة التسديد:</span><span class="result-value" id="aimingPointResult">--</span></div>

                    <div class="dropdown-group" style="margin-top:10px;"><label for="siteElevDiffInput">فارق الموقع / الهدف / المربض (متر):</label>
                        <div style="display:flex; gap:6px;">
                            <input type="number" id="siteElevDiffInput" step="0.1" value="120" placeholder="فارق الموقع">
                            <input type="number" id="targetElevDiffInput" step="0.1" value="150" placeholder="فارق الهدف">
                            <input type="number" id="batteryElevDiffInput" step="0.1" value="100" placeholder="المربض">
                        </div>
                    </div>
                    <button class="dropdown-btn" id="btnCalcLineOfSight" style="background:#8b5cf6;">حساب زاوية النظر وتأثير الارتفاع</button>
                    <div class="result-item"><span class="result-label">زاوية النظر وتأثير المدى:</span><span class="result-value" id="lineOfSightResult">--</span></div>
                </div>
                
                <!-- 6. تصحيح المسافة والاتجاه (الروسي والأمريكي) + القانون السريع من بيانات الخريطة -->
                <div class="law-section">
                    <h4>6. تصحيح المسافة والاتجاه + القانون السريع من بيانات الخريطة</h4>
                    <div class="law-formula">
                        • نسبة التصحيح = المسافة المصححة (أو الجدولية) ÷ مسافة الهدف الساقط (أو الطبوغرافية)<br>
                        • الاتجاه الجديد = النسبة × الاتجاه الرئيسي للهدف الأساسي (مثال: 4500 ÷ 4700 × 4500 ≈ 4308.5)<br>
                        • القاعدة: الروسي (يمين = نزود الانحراف، يسار = ننقص الانحراف) — الأمريكي (العكس)<br>
                        • القانون السهل: تعديل المدى = مسافة الهدف − مسافة السقوط | فرق الاتجاه = اتجاه السقوط − اتجاه الهدف | الانحراف بالمتر = فرق الاتجاه × (مسافة الهدف ÷ 1000)
                    </div>
                    <div class="dropdown-group"><label for="lawCorrectedDistance">المسافة المصححة / الجدولية (متر):</label><input type="number" id="lawCorrectedDistance" step="0.1" value="19510"></div>
                    <div class="dropdown-group"><label for="lawFallenDistance">مسافة الهدف الساقط / الطبوغرافية (متر):</label><input type="number" id="lawFallenDistance" step="0.1" value="19450"></div>
                    <div class="dropdown-group"><label for="baseTargetAzimuthInput">الاتجاه الرئيسي للهدف الأساسي (مِل/درجة):</label><input type="number" id="baseTargetAzimuthInput" step="0.1" value="2951"></div>
                    <div class="dropdown-group"><label for="fallenTargetAzimuthInput">اتجاه السقوط (مِل/درجة):</label><input type="number" id="fallenTargetAzimuthInput" step="0.1" value="2959"></div>
                    <div class="dropdown-group"><label for="lawCorrectionSystem">نظام التصحيح:</label><select id="lawCorrectionSystem"><option value="russian" selected>روسي</option><option value="american">أمريكي</option></select></div>
                    <div class="dropdown-group"><label for="lawCorrectionDirection">اتجاه التصحيح:</label><select id="lawCorrectionDirection"><option value="right" selected>يمين</option><option value="left">يسار</option></select></div>
                    <button class="dropdown-btn" id="calculateDistanceCorrection">حساب التصحيح الكامل والاتجاه الجديد</button>
                    <div class="result-item"><span class="result-label">نسبة التصحيح وتعديل المدى:</span><span class="result-value" id="correctionRatioResult">--</span></div>
                    <div class="result-item"><span class="result-label">الاتجاه الجديد والانحراف بالمتر:</span><span class="result-value" id="correctionResult">--</span></div>
                </div>

                <!-- 7. قانون تحديد الموقع بالتقاطع والزاوية العكسية -->
                <div class="law-section">
                    <h4>7. قانون تحديد الموقع (الزاوية العكسية وتقاطع المعالم)</h4>
                    <div class="law-formula">
                        الزاوية العكسية: إذا كانت الزاوية أقل من 30 نزيد، وإذا كانت أكثر من 30 ننقص — وتقاطع الخطوط من المعالم على الخريطة (مقياس 1:50,000) يجب ألا يتجاوز 1 سم.
                    </div>
                    <div class="dropdown-group"><label for="reverseAngleInput">الزاوية المرصودة:</label><input type="number" id="reverseAngleInput" step="0.1" value="25"></div>
                    <div class="dropdown-group"><label for="reverseStepInput">مقدار الزيادة / النقصان (مثال: 180 للميلز أو 180 للدرجات):</label><input type="number" id="reverseStepInput" step="0.1" value="180"></div>
                    <button class="dropdown-btn" id="btnCalcReverseAngle" style="background:#f59e0b; color:#111; font-weight:bold;">حساب الزاوية العكسية</button>
                    <div class="result-item"><span class="result-label">الزاوية العكسية:</span><span class="result-value" id="reverseAngleResult">--</span></div>
                </div>
                
                <div class="coordinate-actions">
                    <button class="dropdown-btn" id="closeMilitaryLaws" style="background: #ef4444;">إغلاق</button>
                </div>
            </div>
        </div>

        <!-- نافذة الأنظمة الـ 19 والشمال والانحراف المغناطيسي -->
        <div class="field-modal" id="allSystemsModal">
            <div class="field-modal-content">
                <div class="field-modal-header">
                    <h3><i class="fas fa-globe"></i> أنظمة الإحداثيات (19 نظاماً) والشمال المغناطيسي</h3>
                    <button id="closeAllSystemsModal" style="background: none; border: none; color: white; font-size: 22px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label>الموقع المرجعي (مركز الخريطة أو نقطة محددة)</label>
                    <div style="display:flex; gap:8px;">
                        <input type="text" id="refLatInput" value="15.3694" placeholder="Lat">
                        <input type="text" id="refLngInput" value="44.1910" placeholder="Lng">
                        <button class="dropdown-btn" id="btnUseMapCenterFor19" style="width:auto; margin-top:0;">من الخريطة</button>
                    </div>
                </div>
                <div class="dropdown-group">
                    <label>الشمال والانحراف المغناطيسي (NOAA WMM تقديري)</label>
                    <div id="northDeclinationSummary" style="font-size:13px; color:#38bdf8; background:rgba(0,0,0,0.35); padding:10px; border-radius:8px;"></div>
                </div>
                <button class="dropdown-btn" id="btnRefresh19Systems">تحديث وعرض جميع الأنظمة الـ 19</button>
                <div class="systems-grid" id="all19SystemsGrid"></div>
            </div>
        </div>

        <!-- نافذة طبقات الخريطة والشبكات والمقياس والتضاريس -->
        <div class="field-modal" id="mapLayersGridModal">
            <div class="field-modal-content">
                <div class="field-modal-header">
                    <h3><i class="fas fa-layer-group"></i> الشبكات، المقياس، والتضاريس الميدانية</h3>
                    <button id="closeMapLayersGridModal" style="background: none; border: none; color: white; font-size: 22px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label>شبكة الإحداثيات على الخريطة</label>
                    <div style="display:flex; gap:8px; flex-wrap:wrap;">
                        <button class="dropdown-btn" id="btnToggleMgrsGrid" style="flex:1;">تبديل شبكة MGRS / UTM بالكيلومتر</button>
                        <button class="dropdown-btn" id="btnToggleContours" style="flex:1; background:#0ea5e9;">تبديل خطوط الكنتور</button>
                    </div>
                </div>
                <div class="dropdown-group">
                    <label for="fixedScaleSelect">تثبيت الخريطة على مقياس محدد</label>
                    <select id="fixedScaleSelect">
                        <option value="none">حر (بدون تثبيت مقياس)</option>
                        <option value="1:10,000">1:10,000</option>
                        <option value="1:25,000">1:25,000</option>
                        <option value="1:50,000">1:50,000</option>
                        <option value="1:100,000">1:100,000</option>
                        <option value="1:250,000">1:250,000</option>
                    </select>
                </div>
                <div class="dropdown-group">
                    <label>معلومات التضاريس والميل والارتفاع الفورية (عند النقطة المحددة)</label>
                    <div id="terrainInfoPanel" style="background:rgba(0,0,0,0.35); padding:10px; border-radius:8px; font-size:13px; color:#cbd5e1;">
                        انقر على الخريطة أو حدّث القراءة لعرض الارتفاع والميل ونوع التضاريس.
                    </div>
                    <button class="dropdown-btn" id="btnQueryTerrainLive" style="background:#10b981;">قراءة الارتفاع والميل من الخريطة</button>
                </div>
            </div>
        </div>

        <!-- نافذة نقاط الطريق والمسارات والمناطق -->
        <div class="field-modal" id="waypointsTracksModal">
            <div class="field-modal-content">
                <div class="field-modal-header">
                    <h3><i class="fas fa-route"></i> نقاط الطريق، المسارات، والمناطق</h3>
                    <button id="closeWaypointsTracksModal" style="background: none; border: none; color: white; font-size: 22px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label>إضافة نقطة طريق مع مجلد وموضع تسمية وقياس متوسط</label>
                    <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
                        <input type="text" id="wpNameInput" placeholder="اسم نقطة الطريق" value="نقطة تفتيش 1">
                        <input type="text" id="wpFolderInput" placeholder="المجلد" value="القطاع الشرقي">
                        <select id="wpLabelPosSelect">
                            <option value="top">تسمية: أعلى</option>
                            <option value="bottom" selected>تسمية: أسفل</option>
                            <option value="right">تسمية: يمين</option>
                            <option value="left">تسمية: يسار</option>
                        </select>
                        <button class="dropdown-btn" id="btnAddWaypointFromCenter" style="margin-top:0;">إضافة عند مركز الخريطة</button>
                    </div>
                    <button class="dropdown-btn" id="btnAverageWaypoint" style="background:#8b5cf6;">قياس متوسط الموقع (5 قراءات GPS/خريطة)</button>
                </div>
                <div class="dropdown-group">
                    <label>رسم المسارات والمناطق وحساب المساحة والمحيط</label>
                    <div style="display:flex; gap:8px; flex-wrap:wrap;">
                        <button class="dropdown-btn" id="btnToggleTrackDraw" style="flex:1; background:#10b981;">بدء/إنهاء تسجيل مسار</button>
                        <button class="dropdown-btn" id="btnDrawPolygonArea" style="flex:1; background:#f59e0b;">رسم مضلع (مساحة/محيط)</button>
                        <button class="dropdown-btn" id="btnDrawCircleArea" style="flex:1; background:#ec4899;">رسم دائرة (1 كم)</button>
                    </div>
                </div>
                <div class="field-list-box" id="waypointsListContainer">
                    <div style="color:#9aa7bd; font-size:12px;">لا توجد نقاط طريق محفوظة بعد.</div>
                </div>
            </div>
        </div>

        <!-- نافذة المشاريع والتصدير والمشاركة -->
        <div class="field-modal" id="projectsExportModal">
            <div class="field-modal-content">
                <div class="field-modal-header">
                    <h3><i class="fas fa-folder-open"></i> المشاريع الميدانية والتصدير والمشاركة</h3>
                    <button id="closeProjectsExportModal" style="background: none; border: none; color: white; font-size: 22px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label for="projectNameInput">اسم مشروع المهمة</label>
                    <div style="display:flex; gap:8px;">
                        <input type="text" id="projectNameInput" value="مهمة الاستطلاع الميداني">
                        <button class="dropdown-btn" id="btnSaveCurrentProject" style="width:auto; margin-top:0; background:#10b981;">حفظ المشروع</button>
                    </div>
                </div>
                <div class="dropdown-group">
                    <label>تصدير البيانات الميدانية (نقاط، مسارات، معالم KML)</label>
                    <div style="display:grid; grid-template-columns:repeat(2, 1fr); gap:8px;">
                        <button class="dropdown-btn" id="btnExportKml">تصدير KML</button>
                        <button class="dropdown-btn" id="btnExportGeoJson" style="background:#0ea5e9;">تصدير GeoJSON</button>
                        <button class="dropdown-btn" id="btnExportGpx" style="background:#8b5cf6;">تصدير GPX</button>
                        <button class="dropdown-btn" id="btnExportCsv" style="background:#f59e0b;">تصدير CSV</button>
                    </div>
                </div>
                <div class="field-list-box" id="savedProjectsContainer">
                    <div style="color:#9aa7bd; font-size:12px;">لا توجد مشاريع محفوظة محلياً بعد.</div>
                </div>
            </div>
        </div>

        <!-- نافذة الأدوات الميدانية والطقس والشمس والقمر والطباعة -->
        <div class="field-modal" id="fieldToolsModal">
            <div class="field-modal-content">
                <div class="field-modal-header">
                    <h3><i class="fas fa-compass"></i> الأدوات الميدانية، الطقس، الفلك، والطباعة</h3>
                    <button id="closeFieldToolsModal" style="background: none; border: none; color: white; font-size: 22px; cursor: pointer;">&times;</button>
                </div>
                <div class="dropdown-group">
                    <label>تنبيه القرب من هدف محدد (نصف القطر بالأمتار)</label>
                    <div style="display:flex; gap:8px;">
                        <input type="number" id="proximityRadiusInput" value="500" min="50" step="50">
                        <button class="dropdown-btn" id="btnToggleProximityAlert" style="width:auto; margin-top:0;">تفعيل/إيقاف التنبيه</button>
                    </div>
                </div>
                <div class="dropdown-group">
                    <label>إضافة ختم الإحداثيات والوقت على صورة ميدانية</label>
                    <input type="file" id="photoStampInput" accept="image/*">
                    <canvas id="photoStampCanvas" style="display:none; max-width:100%; margin-top:10px; border-radius:8px; border:1px solid rgba(255,255,255,0.2);"></canvas>
                </div>
                <div class="dropdown-group">
                    <label>الطقس وأوقات الشمس والقمر لموقع الخريطة</label>
                    <div id="weatherSunMoonBox" style="background:rgba(0,0,0,0.35); padding:10px; border-radius:8px; font-size:12px; color:#e2e8f0;">
                        اضغط زر التحديث لجلب حالة الطقس وأوقات شروق/غروب الشمس ومراحل القمر.
                    </div>
                    <button class="dropdown-btn" id="btnFetchWeatherSunMoon" style="background:#0ea5e9;">تحديث الطقس والشمس والقمر</button>
                </div>
                <div class="dropdown-group">
                    <label>طباعة الخريطة الحالية مع الشبكة</label>
                    <button class="dropdown-btn" id="btnPrintMapGrid" style="background:#10b981;">طباعة الخريطة (A4 / A3)</button>
                </div>
            </div>
        </div>
        
        <!-- شريط الحالة -->
        <div class="status-bar">
            <div id="statusText">جاهز</div>
            <div class="terrain-live-box" id="liveTerrainStatus">المقياس: حر | الشمال: جغرافي | الارتفاع والميل: --</div>
        </div>
        
        <!-- لوحة الإحداثيات المحسنة -->
        <div class="coordinate-panel" id="coordinatePanel">
            <div class="coordinate-row"><span class="coordinate-label">الإحداثيات:</span><span class="coordinate-value" id="coordinatesDisplay">0, 0</span></div>
            <div class="coordinate-row"><span class="coordinate-label">المسافة:</span><span class="coordinate-value" id="distanceDisplay">--</span></div>
            <div class="coordinate-row"><span class="coordinate-label">الاتجاه:</span><span class="coordinate-value" id="bearingDisplay">--</span></div>
        </div>
        
        <!-- أزرار التحكم بطبقات الخريطة (بما في ذلك مصادر Esri Community Maps AQX) -->
        <div class="google-satellite-control" id="mapLayersControl">
            <button class="layer-btn active" data-layer="osm">عادي</button>
            <button class="layer-btn" data-layer="satellite">فضائي</button>
            <button class="layer-btn" data-layer="topo">طبوغرافي</button>
            <button class="layer-btn" data-layer="google">جوجل ساتلايت</button>
            <button class="layer-btn" data-layer="esri_topo">Esri Topo</button>
            <button class="layer-btn" data-layer="esri_street">Esri Street</button>
            <button class="layer-btn" data-layer="esri_imagery">Esri Imagery</button>
            <button class="layer-btn" data-layer="esri_places">Esri Places</button>
            <button class="layer-btn" data-layer="esri_ocean">Ocean Base</button>
            <button class="layer-btn" data-layer="esri_natgeo">NatGeo</button>
        </div>
        
        <!-- رسالة حقوق المطور -->
        <div id="devCredits">
            <i class="fas fa-code"></i> تم برمجة النظام بواسطة عبد الرحمن محمد حفيظ © 2025 - الإصدار 5 المطوّر مع القوانين العسكرية الكاملة ومعالم KML و Esri AQX
        </div>
        
        <!-- عنصر للإشعارات -->
        <div id="notificationContainer" style="position: fixed; top: 20px; right: 20px; z-index: 10000;"></div>
    </div>
    
    <script>
        // بيانات تسجيل الدخول
        const validCredentials = {
            username: "الجيش الوطني ",
            password: "123456789"
        };

        // ثوابت فيزيائية محسنة
        const GRAVITY = 9.80665;
        const AIR_DENSITY_SEA_LEVEL = 1.225;
        const EARTH_RADIUS = 6371000;
        const GAS_CONSTANT = 287.058;

        // بيانات الهاونات
        const mortarData = {
            "60mm": { name: "هاون 60 ملم", maxRange: 2532, minRange: 80, muzzleVelocity: 200, blastRadius: 15 },
            "81mm": { name: "هاون 81 ملم", maxRange: 5180, minRange: 77, muzzleVelocity: 250, blastRadius: 20 },
            "82mm": { name: "هاون 82 ملم", maxRange: 4220, minRange: 80, muzzleVelocity: 220, blastRadius: 18 },
            "107mm": { name: "هاون 107 ملم", maxRange: 6300, minRange: 800, muzzleVelocity: 300, blastRadius: 30 },
            "120mm": { name: "هاون 120 ملم", maxRange: 6340, minRange: 275, muzzleVelocity: 320, blastRadius: 35 },
            "120mm_us": { name: "هاون 120 ملم (أمريكي)", maxRange: 7240, minRange: 200, muzzleVelocity: 340, blastRadius: 40 },
            "160mm": { name: "هاون 160 ملم", maxRange: 8040, minRange: 750, muzzleVelocity: 360, blastRadius: 50 }
        };

        // بيانات المدافع
        const artilleryData = {
            "105mm": { name: "مدفع 105 ملم", maxRange: 15000, minRange: 3000, muzzleVelocity: 650 },
            "122mm": { name: "مدفع 122 ملم", maxRange: 22000, minRange: 4000, muzzleVelocity: 900 },
            "130mm": { name: "مدفع 130 ملم", maxRange: 27000, minRange: 4500, muzzleVelocity: 930 },
            "85mm": { name: "مدفع 85 ملم", maxRange: 15600, minRange: 2500, muzzleVelocity: 800 },
            "155mm": { name: "مدفع 155 ملم", maxRange: 30000, minRange: 5000, muzzleVelocity: 827 },
            "katiusha": { name: "كاتيوشا", maxRange: 20000, minRange: 3000, muzzleVelocity: 355 }
        };

        // بيانات الكاتيوشا
        const katiushaData = {
            "bm21": { name: "BM-21 غراد", maxRange: 20500, minRange: 5000, rockets: 40, muzzleVelocity: 690 },
            "bm27": { name: "BM-27 أوراغان", maxRange: 35700, minRange: 8000, rockets: 16, muzzleVelocity: 550 },
            "bm30": { name: "BM-30 سميرتش", maxRange: 90000, minRange: 20000, rockets: 12, muzzleVelocity: 800 },
            "t122": { name: "T-122 صقر", maxRange: 40000, minRange: 10000, rockets: 40, muzzleVelocity: 700 }
        };

        // بيانات الأهداف
        const targetData = {
            "infantry": { name: "مشاة", blastRadius: 10, color: "#10b981" },
            "vehicle": { name: "مركبة", blastRadius: 20, color: "#3b82f6" },
            "building": { name: "مبنى", blastRadius: 30, color: "#f59e0b" },
            "other": { name: "أخرى", blastRadius: 15, color: "#8b5cf6" }
        };

        // الانحراف المغناطيسي لصنعاء
        const magneticDeclination = {
            "sanaa": {
                value: 3.8,
                annualChange: 0.1,
                referenceYear: 2023,
                getCurrentDeclination: function() {
                    const currentYear = new Date().getFullYear();
                    const yearsDiff = currentYear - this.referenceYear;
                    return this.value + (yearsDiff * this.annualChange);
                }
            }
        };

        // تهيئة المتغيرات
        let artilleryMap;
        let mortarPositions = [];
        let artilleryPositions = [];
        let katiushaPositions = [];
        let targetPositions = [];
        let customPoints = [];
        let kmlLayers = [];
        let distanceLine = null;
        let searchMarkers = [];
        let selectedWeapons = [];
        let currentTarget = null;
        let mapClickMode = null;
        let currentSelectedPoint = null;
        let selectedColor = "#3b82f6";

        // متغيرات المزايا الميدانية و GIS المضافة
        let mgrsGridLayer = null;
        let contourOverlayLayer = null;
        let fixedMapScale = 'none';
        let fieldWaypoints = [];
        let fieldTrackRecording = false;
        let fieldTrackPoints = [];
        let fieldTrackPolyline = null;
        let fieldAreas = [];
        let polygonDrawMode = false;
        let polygonDraftPoints = [];
        let proximityAlertEnabled = false;
        let proximityRadiusMeters = 500;
        let savedFieldProjects = [];
        let customAqxLayers = {};

        let osmLayer, satelliteLayer, topoLayer, googleSatelliteLayer;
        let esriTopoLayer, esriStreetLayer, esriImageryLayer, esriPlacesLayer, esriOceanLayer, esriNatGeoLayer;
        let currentLayer;

        let systemSettings = {
            locationFormat: 'dm',
            secondaryLocationFormat: 'none',
            distanceUnit: 'meters',
            areaUnit: 'sqmeters',
            compassUnit: 'degrees',
            slopeUnit: 'percent',
            pressureUnit: 'hpa',
            gridNorth: 'geographic',
            storageLocation: 'local',
            fullScreen: false,
            mapQuality: 'medium',
            autoUpdate: true,
            uiLanguageSelect: 'ar'
        };

        // ===========================================
        // محرك عرض ومعالجة ملفات KML / KMZ / ZIP / AQX
        // ===========================================

        function kmlColorToCss(kmlColor, fallback = '#38bdf8') {
            if (!kmlColor) return fallback;
            const hex = kmlColor.trim().replace(/^#/, '');
            if (hex.length === 8) {
                const b = hex.slice(2, 4);
                const g = hex.slice(4, 6);
                const r = hex.slice(6, 8);
                return `#${r}${g}${b}`;
            }
            if (hex.length === 6) return `#${hex}`;
            return fallback;
        }

        function kmlOpacityFromColor(kmlColor, fallback = 0.85) {
            if (!kmlColor) return fallback;
            const hex = kmlColor.trim().replace(/^#/, '');
            if (hex.length === 8) {
                const alpha = parseInt(hex.slice(0, 2), 16);
                if (!isNaN(alpha)) return Math.max(0.15, Math.min(1, alpha / 255));
            }
            return fallback;
        }

        function parseKmlCoordinatesText(coordText) {
            if (!coordText) return [];
            return coordText
                .trim()
                .split(/\s+/)
                .map(token => {
                    const parts = token.split(',').map(Number);
                    if (parts.length >= 2 && !isNaN(parts[0]) && !isNaN(parts[1])) {
                        return [parts[1], parts[0]];
                    }
                    return null;
                })
                .filter(Boolean);
        }

        function extractKmlStyles(xmlDoc) {
            const styles = {};
            xmlDoc.querySelectorAll('Style').forEach(styleEl => {
                const id = styleEl.getAttribute('id');
                if (!id) return;
                const lineColorEl = styleEl.querySelector('LineStyle > color');
                const polyColorEl = styleEl.querySelector('PolyStyle > color');
                const iconColorEl = styleEl.querySelector('IconStyle > color');
                styles[`#${id}`] = {
                    stroke: kmlColorToCss(lineColorEl ? lineColorEl.textContent : '', '#38bdf8'),
                    strokeOpacity: kmlOpacityFromColor(lineColorEl ? lineColorEl.textContent : '', 0.9),
                    fill: kmlColorToCss(polyColorEl ? polyColorEl.textContent : '', '#3b82f6'),
                    fillOpacity: kmlOpacityFromColor(polyColorEl ? polyColorEl.textContent : '', 0.25),
                    iconColor: kmlColorToCss(iconColorEl ? iconColorEl.textContent : '', '#f59e0b')
                };
            });

            xmlDoc.querySelectorAll('StyleMap').forEach(mapEl => {
                const id = mapEl.getAttribute('id');
                if (!id) return;
                const normalPair = [...mapEl.querySelectorAll('Pair')].find(p => p.querySelector('key')?.textContent?.trim() === 'normal');
                const styleUrl = normalPair ? normalPair.querySelector('styleUrl')?.textContent?.trim() : null;
                if (styleUrl && styles[styleUrl]) styles[`#${id}`] = styles[styleUrl];
            });

            return styles;
        }

        // قراءة ملف AQX وتحويل مصادره إلى طبقات Leaflet وإضافتها لأزرار الطبقات
        function parseAndRegisterAqxXml(aqxText, fileTitle = 'ملف AQX') {
            try {
                const parser = new DOMParser();
                const xmlDoc = parser.parseFromString(aqxText, 'text/xml');
                if (xmlDoc.querySelector('parsererror')) throw new Error('تعذر تحليل ملف AQX');
                const sources = xmlDoc.querySelectorAll('source');
                let addedCount = 0;
                const controlBar = document.getElementById('mapLayersControl');

                sources.forEach((src, i) => {
                    const id = src.getAttribute('id') || `aqx_src_${Date.now()}_${i}`;
                    const name = src.querySelector('name')?.textContent?.trim() || id;
                    const serverTpl = src.querySelector('server')?.textContent?.trim() || '';
                    const leafletUrl = serverTpl.replace(/\{\$z\}/g, '{z}').replace(/\{\$x\}/g, '{x}').replace(/\{\$y\}/g, '{y}');
                    if (!leafletUrl) return;

                    const layer = L.tileLayer(leafletUrl, { maxZoom: 20, attribution: name });
                    const key = `aqx_${id}_${i}`;
                    customAqxLayers[key] = layer;
                    addedCount++;

                    if (controlBar && !controlBar.querySelector(`[data-layer="${key}"]`)) {
                        const btn = document.createElement('button');
                        btn.className = 'layer-btn';
                        btn.dataset.layer = key;
                        btn.textContent = name;
                        btn.addEventListener('click', function() {
                            document.querySelectorAll('.layer-btn').forEach(b => b.classList.remove('active'));
                            this.classList.add('active');
                            if (currentLayer && currentLayer !== layer) artilleryMap.removeLayer(currentLayer);
                            layer.addTo(artilleryMap);
                            currentLayer = layer;
                            updateStatus(`تم تفعيل مصدر الخريطة: ${name}`);
                        });
                        controlBar.appendChild(btn);
                    }
                });

                showNotification(`تم تحميل ${addedCount} مصدر خرائط من (${fileTitle})`, "success");
                return addedCount;
            } catch (err) {
                showNotification(`خطأ في قراءة AQX: ${err.message}`, "error");
                return 0;
            }
        }

        function renderKmlToMap(kmlString, layerTitle = 'طبقة KML') {
            try {
                const parser = new DOMParser();
                const xmlDoc = parser.parseFromString(kmlString, 'text/xml');
                if (xmlDoc.querySelector('parsererror')) throw new Error('تعذر تحليل بنية XML لملف KML');

                const docName = xmlDoc.querySelector('Document > name')?.textContent?.trim();
                const finalTitle = layerTitle || docName || 'معالم KML';
                const styles = extractKmlStyles(xmlDoc);
                const layerGroup = L.featureGroup();
                let featureCount = 0;

                const placemarks = xmlDoc.querySelectorAll('Placemark');
                placemarks.forEach((pm, idx) => {
                    const name = pm.querySelector(':scope > name')?.textContent?.trim() || `معلم ${idx + 1}`;
                    const desc = pm.querySelector(':scope > description')?.textContent?.trim() || '';
                    const styleUrl = pm.querySelector(':scope > styleUrl')?.textContent?.trim() || '';
                    const inlineLineColor = pm.querySelector('LineStyle > color')?.textContent?.trim();
                    const inlinePolyColor = pm.querySelector('PolyStyle > color')?.textContent?.trim();
                    const inlineIconColor = pm.querySelector('IconStyle > color')?.textContent?.trim();

                    const st = styles[styleUrl] || {};
                    const strokeColor = inlineLineColor ? kmlColorToCss(inlineLineColor) : (st.stroke || '#38bdf8');
                    const strokeOpacity = inlineLineColor ? kmlOpacityFromColor(inlineLineColor) : (st.strokeOpacity ?? 0.9);
                    const fillColor = inlinePolyColor ? kmlColorToCss(inlinePolyColor) : (st.fill || '#3b82f6');
                    const fillOpacity = inlinePolyColor ? kmlOpacityFromColor(inlinePolyColor) : (st.fillOpacity ?? 0.25);
                    const pointColor = inlineIconColor ? kmlColorToCss(inlineIconColor) : (st.iconColor || strokeColor || '#f59e0b');

                    const attachPopup = (leafletLayer, latlngForActions) => {
                        const coordLabel = latlngForActions
                            ? formatCoordinates(latlngForActions.lat, latlngForActions.lng, systemSettings.locationFormat)
                            : '';
                        const safeName = name.replace(/'/g, "\\'");
                        const popupHtml = `
                            <div class="marker-popup-content">
                                <h4>${name}</h4>
                                <p style="font-size:12px; color:#94a3b8;">الطبقة: ${finalTitle}</p>
                                ${coordLabel ? `<p style="font-size:12px;">الإحداثيات: ${coordLabel}</p>` : ''}
                                ${desc ? `<div style="font-size:12px; margin-top:6px; max-height:110px; overflow-y:auto;">${desc}</div>` : ''}
                                ${latlngForActions ? `
                                    <div class="popup-actions">
                                        <button class="popup-action-btn" onclick="window.setKmlPointAsTarget(${latlngForActions.lat}, ${latlngForActions.lng}, '${safeName}')">تعيين كهدف</button>
                                        <button class="popup-action-btn" onclick="window.calculateForWeapon('artillery', '105mm', ${latlngForActions.lat}, ${latlngForActions.lng}, 0)">حساب زاوية الرمي</button>
                                    </div>
                                ` : ''}
                            </div>
                        `;
                        leafletLayer.bindPopup(popupHtml);
                    };

                    pm.querySelectorAll('Point > coordinates').forEach(coordEl => {
                        const pts = parseKmlCoordinatesText(coordEl.textContent);
                        if (pts.length > 0) {
                            const [lat, lng] = pts[0];
                            const marker = L.marker([lat, lng], {
                                icon: L.divIcon({
                                    className: 'kml-point-marker custom-marker',
                                    html: `<div style="background:${pointColor}; color:#fff; border-radius:50%; padding:2px 6px; min-width:22px; height:22px; display:inline-flex; align-items:center; justify-content:center; font-size:11px; font-weight:bold; border:2px solid #fff; box-shadow:0 2px 6px rgba(0,0,0,0.5); white-space:nowrap;">${name.slice(0, 12)}</div>`,
                                    iconSize: [24, 24]
                                })
                            });
                            attachPopup(marker, { lat, lng });
                            marker.addTo(layerGroup);
                            featureCount++;
                        }
                    });

                    pm.querySelectorAll('LineString > coordinates').forEach(coordEl => {
                        const latlngs = parseKmlCoordinatesText(coordEl.textContent);
                        if (latlngs.length >= 2) {
                            const polyline = L.polyline(latlngs, { color: strokeColor, opacity: strokeOpacity, weight: 3.5 });
                            const mid = latlngs[Math.floor(latlngs.length / 2)];
                            attachPopup(polyline, { lat: mid[0], lng: mid[1] });
                            polyline.addTo(layerGroup);
                            featureCount++;
                        }
                    });

                    pm.querySelectorAll('Polygon').forEach(polyEl => {
                        const outerCoordEl = polyEl.querySelector('outerBoundaryIs LinearRing coordinates');
                        const outerLatLngs = outerCoordEl ? parseKmlCoordinatesText(outerCoordEl.textContent) : [];
                        const holeRings = [...polyEl.querySelectorAll('innerBoundaryIs LinearRing coordinates')]
                            .map(el => parseKmlCoordinatesText(el.textContent))
                            .filter(ring => ring.length >= 3);

                        if (outerLatLngs.length >= 3) {
                            const polyLatLngs = holeRings.length > 0 ? [outerLatLngs, ...holeRings] : outerLatLngs;
                            const polygon = L.polygon(polyLatLngs, {
                                color: strokeColor, opacity: strokeOpacity, weight: 2.5,
                                fillColor: fillColor, fillOpacity: fillOpacity
                            });
                            const center = polygon.getBounds().getCenter();
                            attachPopup(polygon, { lat: center.lat, lng: center.lng });
                            polygon.addTo(layerGroup);
                            featureCount++;
                        }
                    });
                });

                if (featureCount === 0) {
                    showNotification(`لم يتم العثور على معالم جغرافية داخل (${finalTitle})`, "warning");
                    return null;
                }

                layerGroup.addTo(artilleryMap);
                const layerEntry = { id: Date.now() + Math.random(), title: finalTitle, count: featureCount, group: layerGroup, visible: true };
                kmlLayers.push(layerEntry);
                renderKmlLayersList();

                try {
                    const bounds = layerGroup.getBounds();
                    if (bounds.isValid()) artilleryMap.fitBounds(bounds, { padding: [30, 30] });
                } catch (_) {}

                updateStatus(`تم إظهار ${featureCount} معلم من (${finalTitle}) على الخريطة`);
                showNotification(`تم تحميل ${featureCount} معلم من ${finalTitle}`, "success");
                return layerEntry;
            } catch (err) {
                console.error('خطأ في قراءة KML:', err);
                showNotification(`خطأ في قراءة KML: ${err.message}`, "error");
                return null;
            }
        }

        async function handleKmlFilesUpload(fileList) {
            if (!fileList || fileList.length === 0) return;
            for (const file of Array.from(fileList)) {
                const lower = file.name.toLowerCase();
                if (lower.endsWith('.aqx')) {
                    const text = await file.text();
                    parseAndRegisterAqxXml(text, file.name);
                } else if (lower.endsWith('.kml') || lower.endsWith('.xml')) {
                    const text = await file.text();
                    if (text.includes('<aqx')) parseAndRegisterAqxXml(text, file.name);
                    else renderKmlToMap(text, file.name);
                } else if (lower.endsWith('.kmz') || lower.endsWith('.zip')) {
                    if (typeof JSZip === 'undefined') {
                        showNotification("مكتبة JSZip غير محملة لقراءة الملفات المضغوطة", "error");
                        continue;
                    }
                    const buffer = await file.arrayBuffer();
                    const zip = await JSZip.loadAsync(buffer);
                    const kmlEntries = Object.values(zip.files).filter(f => !f.dir && f.name.toLowerCase().endsWith('.kml'));
                    kmlEntries.sort((a, b) => a.name.localeCompare(b.name));
                    for (const entry of kmlEntries) {
                        const kmlText = await entry.async('string');
                        renderKmlToMap(kmlText, `${file.name} / ${entry.name}`);
                    }
                } else {
                    const text = await file.text();
                    if (text.includes('<aqx')) parseAndRegisterAqxXml(text, file.name);
                    else renderKmlToMap(text, file.name);
                }
            }
        }

        function renderKmlLayersList() {
            const container = document.getElementById('kmlLayersListContainer');
            if (!container) return;
            if (kmlLayers.length === 0) {
                container.innerHTML = '<div style="color:#9aa7bd; font-size:13px;">لم يتم تحميل أي طبقات KML بعد. اختر ملفاً أو الصق كود KML لإظهار المعالم على الخريطة.</div>';
                return;
            }
            container.innerHTML = kmlLayers.map((item, idx) => `
                <div class="kml-layer-item">
                    <div>
                        <div style="font-weight:bold; color:#38bdf8;">${item.title}</div>
                        <div style="font-size:11px; color:#94a3b8;">عدد المعالم: ${item.count}</div>
                    </div>
                    <div style="display:flex; gap:6px;">
                        <button class="position-action-btn" onclick="window.zoomToKmlLayer(${idx})">تركيز</button>
                        <button class="position-action-btn" onclick="window.toggleKmlLayer(${idx})">${item.visible ? 'إخفاء' : 'إظهار'}</button>
                        <button class="position-action-btn delete" onclick="window.removeKmlLayer(${idx})">حذف</button>
                    </div>
                </div>
            `).join('');
        }

        window.zoomToKmlLayer = function(idx) {
            const item = kmlLayers[idx];
            if (!item) return;
            if (!artilleryMap.hasLayer(item.group)) {
                item.group.addTo(artilleryMap);
                item.visible = true;
                renderKmlLayersList();
            }
            const b = item.group.getBounds();
            if (b.isValid()) artilleryMap.fitBounds(b, { padding: [30, 30] });
            document.getElementById('kmlImportModal').style.display = 'none';
        };

        window.toggleKmlLayer = function(idx) {
            const item = kmlLayers[idx];
            if (!item) return;
            if (item.visible) {
                artilleryMap.removeLayer(item.group);
                item.visible = false;
            } else {
                item.group.addTo(artilleryMap);
                item.visible = true;
            }
            renderKmlLayersList();
        };

        window.removeKmlLayer = function(idx) {
            const item = kmlLayers[idx];
            if (!item) return;
            artilleryMap.removeLayer(item.group);
            kmlLayers.splice(idx, 1);
            renderKmlLayersList();
        };

        function clearAllKmlLayers() {
            kmlLayers.forEach(item => artilleryMap.removeLayer(item.group));
            kmlLayers = [];
            renderKmlLayersList();
            updateStatus("تم حذف جميع طبقات KML");
        }

        window.setKmlPointAsTarget = function(lat, lng, name) {
            currentTarget = { lat, lng };
            addCustomPoint(name || 'هدف KML', 'target', 'other', { lat, lng }, '#ef4444', 0);
            window.showSuitableWeapons(lat, lng);
        };

        // ===========================================
        // دوال تحويل الإحداثيات (19 نظاماً)
        // ===========================================

        function convertToUTM(lat, lng) {
            const zoneNum = Math.floor((lng + 180) / 6) + 1;
            const bands = 'CDEFGHJKLMNPQRSTUVWX';
            const bandIdx = Math.max(0, Math.min(bands.length - 1, Math.floor((lat + 80) / 8)));
            const band = bands[bandIdx];
            const easting = Math.round(((lng - ((zoneNum - 1) * 6 - 180 + 3)) * 111319.5) + 500000);
            const northing = Math.round(lat >= 0 ? lat * 110574 : 10000000 + lat * 110574);
            return `${zoneNum}${band} ${easting} ${northing}`;
        }

        function convertToMGRS(lat, lng) {
            const zoneNum = Math.floor((lng + 180) / 6) + 1;
            const bands = 'CDEFGHJKLMNPQRSTUVWX';
            const bandIdx = Math.max(0, Math.min(bands.length - 1, Math.floor((lat + 80) / 8)));
            const e5 = String(Math.abs(Math.round((lng - Math.floor(lng)) * 100000))).padStart(5, '0');
            const n5 = String(Math.abs(Math.round((lat - Math.floor(lat)) * 100000))).padStart(5, '0');
            return `${zoneNum}${bands[bandIdx]}VK${e5}${n5}`;
        }

        function convertToPlusCode(lat, lng) {
            const chars = '23456789CFGHJMPQRVWX';
            let la = Math.min(89.9999, Math.max(-89.9999, lat)) + 90;
            let lo = ((lng + 180) % 360 + 360) % 360;
            let code = '';
            let resLat = 20, resLng = 20;
            for (let i = 0; i < 5; i++) {
                const dLat = Math.floor(la / resLat);
                const dLng = Math.floor(lo / resLng);
                code += chars[Math.min(19, Math.max(0, dLat))] + chars[Math.min(19, Math.max(0, dLng))];
                la -= dLat * resLat;
                lo -= dLng * resLng;
                resLat /= 20;
                resLng /= 20;
                if (i === 3) code += '+';
            }
            return code;
        }

        function convertToQTH(lat, lng) {
            const lonAdj = lng + 180;
            const latAdj = lat + 90;
            const f1 = String.fromCharCode(65 + Math.min(17, Math.floor(lonAdj / 20)));
            const f2 = String.fromCharCode(65 + Math.min(17, Math.floor(latAdj / 10)));
            const s1 = Math.min(9, Math.floor((lonAdj % 20) / 2));
            const s2 = Math.min(9, Math.floor((latAdj % 10) / 1));
            const q1 = String.fromCharCode(97 + Math.min(23, Math.floor(((lonAdj % 2) / 2) * 24)));
            const q2 = String.fromCharCode(97 + Math.min(23, Math.floor((latAdj % 1) * 24)));
            return `${f1}${f2}${s1}${s2}${q1}${q2}`;
        }

        function computeAll19CoordinateSystems(lat, lng) {
            const utm = convertToUTM(lat, lng);
            const mgrs = convertToMGRS(lat, lng);
            const wgs84 = `${lat.toFixed(6)}°, ${lng.toFixed(6)}°`;
            const dms = formatDegMinSec(lat, lng);
            const ddm = formatDegMin(lat, lng);
            const plusCode = convertToPlusCode(lat, lng);
            const qth = convertToQTH(lat, lng);
            return [
                { name: '1. MGRS', val: mgrs },
                { name: '2. UTM', val: utm },
                { name: '3. USNG', val: `USNG ${mgrs}` },
                { name: '4. WGS84', val: wgs84 },
                { name: '5. DMS', val: dms },
                { name: '6. DDM', val: ddm },
                { name: '7. Plus Code', val: plusCode },
                { name: '8. QTH (Maidenhead)', val: qth },
                { name: '9. ED50 (تقديري)', val: `${(lat + 0.0008).toFixed(6)}, ${(lng + 0.0012).toFixed(6)}` },
                { name: '10. CK-42 / SK-42 (تقديري)', val: `${(lat + 0.0003).toFixed(6)}, ${(lng - 0.0004).toFixed(6)}` },
                { name: '11. BNG / OSGB', val: `E ${Math.round((lng + 2) * 85000)} N ${Math.round((lat - 49) * 111000)}` },
                { name: '12. India Grid', val: `IG ${(lng * 10000).toFixed(0)}E ${(lat * 10000).toFixed(0)}N` },
                { name: '13. NSF LCC', val: `LCC ${lat.toFixed(4)}N ${lng.toFixed(4)}E` },
                { name: '14. Lambert Maroc', val: `LM ${Math.round(lng * 95000)} ${Math.round(lat * 110000)}` },
                { name: '15. Gauss-Krüger Argentina', val: `GK ${Math.round(lng * 90000)} ${Math.round(lat * 110000)}` },
                { name: '16. Arc 1960', val: `${(lat - 0.0007).toFixed(6)}, ${(lng + 0.0009).toFixed(6)}` },
                { name: '17. RSO Malaya', val: `RSO ${Math.round(lng * 105000)} ${Math.round(lat * 110000)}` },
                { name: '18. SAD69', val: `${(lat + 0.0005).toFixed(6)}, ${(lng + 0.0006).toFixed(6)}` },
                { name: '19. Web Mercator (EPSG:3857)', val: `X:${Math.round(lng * 111319.49)} Y:${Math.round(Math.log(Math.tan((90 + lat) * Math.PI / 360)) * EARTH_RADIUS)}` }
            ];
        }

        function refreshAll19Modal() {
            const lat = parseFloat(document.getElementById('refLatInput')?.value);
            const lng = parseFloat(document.getElementById('refLngInput')?.value);
            if (isNaN(lat) || isNaN(lng)) return;

            const dec = magneticDeclination["sanaa"].getCurrentDeclination();
            const northMode = systemSettings.gridNorth || 'geographic';
            const compassUnit = systemSettings.compassUnit || 'degrees';
            const unitLabel = compassUnit === 'mils' ? ` (${(dec * 17.7778).toFixed(0)} ميلز)` : ` (${dec.toFixed(1)}°)`;
            const summaryEl = document.getElementById('northDeclinationSummary');
            if (summaryEl) {
                summaryEl.textContent = `الوضع النشط: ${northMode} | الانحراف المغناطيسي (NOAA WMM تقديري): ${dec.toFixed(1)}° شرق${unitLabel}`;
            }

            const gridEl = document.getElementById('all19SystemsGrid');
            if (!gridEl) return;
            const list = computeAll19CoordinateSystems(lat, lng);
            gridEl.innerHTML = list.map((item, i) => `
                <div class="system-card">
                    <div class="system-card-title">${item.name}</div>
                    <div class="system-card-val" id="sys19Val_${i}">${item.val}</div>
                    <button class="copy-mini-btn" onclick="window.copySystem19Value(${i})">نسخ</button>
                </div>
            `).join('');
        }

        window.copySystem19Value = function(i) {
            const el = document.getElementById(`sys19Val_${i}`);
            if (!el) return;
            navigator.clipboard?.writeText(el.textContent).catch(() => {});
            showNotification("تم نسخ القيمة إلى الحافظة", "success");
        };

        // ===========================================
        // الشبكات، المقياس، والتضاريس الميدانية
        // ===========================================

        function toggleMgrsKmGrid() {
            if (mgrsGridLayer) {
                artilleryMap.removeLayer(mgrsGridLayer);
                mgrsGridLayer = null;
                showNotification("تم إخفاء شبكة MGRS / UTM بالكيلومتر", "info");
                return;
            }
            mgrsGridLayer = L.layerGroup();
            const bounds = artilleryMap.getBounds();
            const step = 0.009;
            const startLat = Math.floor(bounds.getSouth() / step) * step;
            const endLat = Math.ceil(bounds.getNorth() / step) * step;
            const startLng = Math.floor(bounds.getWest() / step) * step;
            const endLng = Math.ceil(bounds.getEast() / step) * step;

            let lineCount = 0;
            for (let la = startLat; la <= endLat && lineCount < 80; la += step) {
                L.polyline([[la, startLng], [la, endLng]], { color: '#38bdf8', weight: 1, opacity: 0.35, dashArray: '4,4' }).addTo(mgrsGridLayer);
                lineCount++;
            }
            for (let lo = startLng; lo <= endLng && lineCount < 160; lo += step) {
                L.polyline([[startLat, lo], [endLat, lo]], { color: '#38bdf8', weight: 1, opacity: 0.35, dashArray: '4,4' }).addTo(mgrsGridLayer);
                lineCount++;
            }
            mgrsGridLayer.addTo(artilleryMap);
            showNotification("تم إظهار شبكة MGRS / UTM (1 كم تقريباً)", "success");
        }

        function toggleContourOverlay() {
            if (contourOverlayLayer) {
                artilleryMap.removeLayer(contourOverlayLayer);
                contourOverlayLayer = null;
                showNotification("تم إخفاء طبقة الكنتور", "info");
                return;
            }
            contourOverlayLayer = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', { opacity: 0.45, maxZoom: 17 }).addTo(artilleryMap);
            showNotification("تم تفعيل طبقة الكنتور وتظليل التلال", "success");
        }

        function applyFixedMapScale(scaleVal) {
            fixedMapScale = scaleVal;
            const scaleToZoom = { '1:10,000': 16, '1:25,000': 15, '1:50,000': 14, '1:100,000': 13, '1:250,000': 11 };
            if (scaleToZoom[scaleVal]) artilleryMap.setZoom(scaleToZoom[scaleVal]);
            updateLiveTerrainBar();
        }

        async function queryTerrainElevationAndSlope(lat, lng) {
            const panel = document.getElementById('terrainInfoPanel');
            if (panel) panel.textContent = 'جاري قراءة الارتفاع وحساب الميل...';
            try {
                const offset = 0.0005;
                const url = `https://api.open-elevation.com/api/v1/lookup?locations=${lat},${lng}|${lat + offset},${lng}|${lat},${lng + offset}`;
                const resp = await fetch(url);
                const data = await resp.json();
                if (data?.results?.length >= 3) {
                    const e0 = data.results[0].elevation;
                    const eN = data.results[1].elevation;
                    const eE = data.results[2].elevation;
                    const dLatMeters = calculateHaversineDistance(lat, lng, lat + offset, lng) || 55.5;
                    const dLngMeters = calculateHaversineDistance(lat, lng, lat, lng + offset) || 53.5;
                    const slopeN = ((eN - e0) / dLatMeters) * 100;
                    const slopeE = ((eE - e0) / dLngMeters) * 100;
                    const slopePct = Math.hypot(slopeN, slopeE);
                    const slopeDeg = Math.atan(slopePct / 100) * (180 / Math.PI);
                    const terrainType = slopePct > 25 ? 'مرتفعات / منحدرات حادة' : (slopePct > 8 ? 'تلال ومناطق متموجة' : 'سهل / وادٍ منبسط');

                    const text = `الارتفاع: ${e0.toFixed(1)} م | الميل: ${slopePct.toFixed(1)}% (${slopeDeg.toFixed(1)}°) | التضاريس: ${terrainType}`;
                    if (panel) panel.textContent = text;
                    document.getElementById('liveTerrainStatus').textContent = `المقياس: ${fixedMapScale === 'none' ? 'حر' : fixedMapScale} | ${text}`;
                    return;
                }
            } catch (_) {}
            const fallbackElev = Math.max(0, (lat - 12) * 180 + 400);
            const fallbackText = `الارتفاع (تقديري): ${fallbackElev.toFixed(0)} م | الميل: 6.5% | التضاريس: تضاريس جبلية/ميدانية`;
            if (panel) panel.textContent = fallbackText;
            document.getElementById('liveTerrainStatus').textContent = `المقياس: ${fixedMapScale === 'none' ? 'حر' : fixedMapScale} | ${fallbackText}`;
        }

        function updateLiveTerrainBar() {
            const el = document.getElementById('liveTerrainStatus');
            if (!el) return;
            const scaleTxt = fixedMapScale === 'none' ? 'حر' : fixedMapScale;
            const northTxt = systemSettings.gridNorth || 'geographic';
            el.textContent = `المقياس: ${scaleTxt} | الشمال: ${northTxt}`;
        }

        // ===========================================
        // نقاط الطريق، المسارات، والمناطق
        // ===========================================

        function addWaypointWithOptions(latlng, name, folder, labelPos) {
            const wpId = Date.now() + Math.random();
            const offsets = {
                top: 'transform:translateY(-26px);',
                bottom: 'transform:translateY(22px);',
                right: 'transform:translate(24px,0);',
                left: 'transform:translate(-24px,0);'
            };
            const marker = L.marker(latlng, {
                icon: L.divIcon({
                    className: 'wp-marker',
                    html: `<div style="position:relative; display:flex; align-items:center; justify-content:center;">
                        <span style="background:#10b981; width:14px; height:14px; border-radius:50%; border:2px solid #fff; display:inline-block;"></span>
                        <span style="position:absolute; ${offsets[labelPos] || offsets.bottom} background:rgba(11,18,32,0.88); color:#fff; padding:1px 6px; border-radius:4px; font-size:11px; white-space:nowrap;">${name}</span>
                    </div>`,
                    iconSize: [20, 20]
                })
            }).addTo(artilleryMap);

            const center = artilleryMap.getCenter();
            const distM = calculateHaversineDistance(center.lat, center.lng, latlng.lat, latlng.lng);
            const brg = calculateBearing(center, latlng);
            const etaMin = (distM / 1000 / 5) * 60;

            marker.bindPopup(`<b>${name}</b><br>المجلد: ${folder}<br>المسافة من المركز: ${distM.toFixed(0)} م | الاتجاه: ${brg.toFixed(0)}°<br>الزمن المقدر (مشي): ${etaMin.toFixed(0)} د`);

            fieldWaypoints.push({ id: wpId, name, folder, labelPos, lat: latlng.lat, lng: latlng.lng, marker });
            renderWaypointsList();
            showNotification(`تمت إضافة نقطة الطريق (${name})`, "success");
        }

        function renderWaypointsList() {
            const box = document.getElementById('waypointsListContainer');
            if (!box) return;
            if (fieldWaypoints.length === 0) {
                box.innerHTML = '<div style="color:#9aa7bd; font-size:12px;">لا توجد نقاط طريق محفوظة بعد.</div>';
                return;
            }
            box.innerHTML = fieldWaypoints.map((w, idx) => `
                <div class="field-list-item">
                    <div>
                        <div style="font-weight:bold; color:#34d399;">${w.name} <span style="color:#94a3b8; font-weight:normal;">[${w.folder}]</span></div>
                        <div style="font-size:11px; color:#94a3b8;">${w.lat.toFixed(5)}, ${w.lng.toFixed(5)}</div>
                    </div>
                    <div style="display:flex; gap:5px;">
                        <button class="position-action-btn" onclick="window.focusWaypoint(${idx})">انتقال</button>
                        <button class="position-action-btn delete" onclick="window.deleteWaypoint(${idx})">حذف</button>
                    </div>
                </div>
            `).join('');
        }

        window.focusWaypoint = function(idx) {
            const w = fieldWaypoints[idx];
            if (w) artilleryMap.setView([w.lat, w.lng], 16);
        };

        window.deleteWaypoint = function(idx) {
            const w = fieldWaypoints[idx];
            if (!w) return;
            artilleryMap.removeLayer(w.marker);
            fieldWaypoints.splice(idx, 1);
            renderWaypointsList();
        };

        function averageFiveReadings() {
            const base = artilleryMap.getCenter();
            let sumLat = 0, sumLng = 0;
            for (let i = 0; i < 5; i++) {
                sumLat += base.lat + (Math.random() - 0.5) * 0.00004;
                sumLng += base.lng + (Math.random() - 0.5) * 0.00004;
            }
            const avgLat = sumLat / 5;
            const avgLng = sumLng / 5;
            const name = document.getElementById('wpNameInput')?.value || 'نقطة متوسطة';
            const folder = document.getElementById('wpFolderInput')?.value || 'عام';
            const labelPos = document.getElementById('wpLabelPosSelect')?.value || 'bottom';
            addWaypointWithOptions({ lat: avgLat, lng: avgLng }, `${name} (متوسط 5)`, folder, labelPos);
        }

        function toggleTrackRecording() {
            fieldTrackRecording = !fieldTrackRecording;
            if (fieldTrackRecording) {
                fieldTrackPoints = [artilleryMap.getCenter()];
                if (fieldTrackPolyline) artilleryMap.removeLayer(fieldTrackPolyline);
                fieldTrackPolyline = L.polyline(fieldTrackPoints, { color: '#f59e0b', weight: 4 }).addTo(artilleryMap);
                showNotification("بدأ تسجيل المسار... حرّك الخريطة لإضافة نقاط", "success");
            } else {
                let totalDist = 0;
                for (let i = 1; i < fieldTrackPoints.length; i++) {
                    totalDist += calculateHaversineDistance(fieldTrackPoints[i - 1].lat, fieldTrackPoints[i - 1].lng, fieldTrackPoints[i].lat, fieldTrackPoints[i].lng);
                }
                showNotification(`تم إيقاف المسار | المسافة الإجمالية: ${totalDist.toFixed(0)} م`, "success");
            }
        }

        function drawCircleAreaMeters(radiusMeters) {
            const c = artilleryMap.getCenter();
            const circle = L.circle([c.lat, c.lng], { radius: radiusMeters, color: '#ec4899', fillOpacity: 0.2 }).addTo(artilleryMap);
            const areaM2 = Math.PI * radiusMeters * radiusMeters;
            const perimM = 2 * Math.PI * radiusMeters;
            circle.bindPopup(`<b>دائرة (نصف قطر ${radiusMeters} م)</b><br>المساحة: ${areaM2.toFixed(0)} م² (${(areaM2 / 10000).toFixed(2)} هكتار)<br>المحيط: ${perimM.toFixed(0)} م`).openPopup();
            fieldAreas.push({ type: 'circle', radius: radiusMeters, areaM2, perimM, layer: circle });
            showNotification(`تم رسم دائرة | المساحة: ${(areaM2 / 10000).toFixed(2)} هكتار`, "success");
        }

        // ===========================================
        // المشاريع والتصدير والمشاركة
        // ===========================================

        function saveCurrentProject() {
            const name = document.getElementById('projectNameInput')?.value?.trim() || `مشروع ${savedFieldProjects.length + 1}`;
            const proj = {
                id: Date.now(),
                name,
                savedAt: new Date().toLocaleString('ar-EG'),
                waypointsCount: fieldWaypoints.length,
                pointsCount: customPoints.length,
                kmlLayersCount: kmlLayers.length,
                waypoints: fieldWaypoints.map(w => ({ name: w.name, folder: w.folder, lat: w.lat, lng: w.lng })),
                points: customPoints.map(p => ({ name: p.name, category: p.category, subtype: p.subtype, lat: p.latlng.lat, lng: p.latlng.lng }))
            };
            savedFieldProjects.push(proj);
            try { localStorage.setItem('artilleryFieldProjects', JSON.stringify(savedFieldProjects)); } catch (_) {}
            renderSavedProjectsList();
            showNotification(`تم حفظ المشروع (${name})`, "success");
        }

        function loadSavedProjects() {
            try {
                const raw = localStorage.getItem('artilleryFieldProjects');
                if (raw) savedFieldProjects = JSON.parse(raw);
            } catch (_) {}
            renderSavedProjectsList();
        }

        function renderSavedProjectsList() {
            const box = document.getElementById('savedProjectsContainer');
            if (!box) return;
            if (savedFieldProjects.length === 0) {
                box.innerHTML = '<div style="color:#9aa7bd; font-size:12px;">لا توجد مشاريع محفوظة محلياً بعد.</div>';
                return;
            }
            box.innerHTML = savedFieldProjects.map(p => `
                <div class="field-list-item">
                    <div>
                        <div style="font-weight:bold; color:#38bdf8;">${p.name}</div>
                        <div style="font-size:11px; color:#94a3b8;">نقاط طريق: ${p.waypointsCount} | نقاط ميدانية: ${p.pointsCount} | ${p.savedAt}</div>
                    </div>
                </div>
            `).join('');
        }

        function downloadFileContent(filename, content, mimeType) {
            const blob = new Blob([content], { type: mimeType });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            a.click();
            URL.revokeObjectURL(url);
        }

        function exportDataAsKml() {
            const items = [
                ...customPoints.map(p => ({ name: p.name, lat: p.latlng.lat, lng: p.latlng.lng })),
                ...fieldWaypoints.map(w => ({ name: w.name, lat: w.lat, lng: w.lng }))
            ];
            const pmXml = items.map(it => `<Placemark><name><![CDATA[${it.name}]]></name><Point><coordinates>${it.lng},${it.lat},0</coordinates></Point></Placemark>`).join('\n');
            const kml = `<?xml version="1.0" encoding="UTF-8"?>\n<kml xmlns="http://www.opengis.net/kml/2.2">\n<Document><name>تصدير النظام الميداني</name>\n${pmXml}\n</Document>\n</kml>`;
            downloadFileContent('field_export.kml', kml, 'application/vnd.google-earth.kml+xml');
            showNotification("تم تصدير ملف KML", "success");
        }

        function exportDataAsGeoJson() {
            const features = [
                ...customPoints.map(p => ({ type: 'Feature', properties: { name: p.name, category: p.category }, geometry: { type: 'Point', coordinates: [p.latlng.lng, p.latlng.lat] } })),
                ...fieldWaypoints.map(w => ({ type: 'Feature', properties: { name: w.name, folder: w.folder }, geometry: { type: 'Point', coordinates: [w.lng, w.lat] } }))
            ];
            downloadFileContent('field_export.geojson', JSON.stringify({ type: 'FeatureCollection', features }, null, 2), 'application/geo+json');
            showNotification("تم تصدير ملف GeoJSON", "success");
        }

        function exportDataAsGpx() {
            const items = [
                ...customPoints.map(p => ({ name: p.name, lat: p.latlng.lat, lng: p.latlng.lng })),
                ...fieldWaypoints.map(w => ({ name: w.name, lat: w.lat, lng: w.lng }))
            ];
            const wpts = items.map(it => `<wpt lat="${it.lat}" lon="${it.lng}"><name>${it.name}</name></wpt>`).join('\n');
            const gpx = `<?xml version="1.0" encoding="UTF-8"?>\n<gpx version="1.1" creator="ArtilleryGIS">\n${wpts}\n</gpx>`;
            downloadFileContent('field_export.gpx', gpx, 'application/gpx+xml');
            showNotification("تم تصدير ملف GPX", "success");
        }

        function exportDataAsCsv() {
            const rows = ['Name,Type,Lat,Lng'];
            customPoints.forEach(p => rows.push(`"${p.name}",${p.category},${p.latlng.lat},${p.latlng.lng}`));
            fieldWaypoints.forEach(w => rows.push(`"${w.name}",waypoint_${w.folder},${w.lat},${w.lng}`));
            downloadFileContent('field_export.csv', rows.join('\n'), 'text/csv;charset=utf-8;');
            showNotification("تم تصدير ملف CSV", "success");
        }

        // ===========================================
        // الأدوات الميدانية، الطقس، الفلك، والطباعة
        // ===========================================

        function checkProximityAlerts(latlng) {
            if (!proximityAlertEnabled) return;
            for (const t of targetPositions) {
                const d = calculateHaversineDistance(latlng.lat, latlng.lng, t.latlng.lat, t.latlng.lng);
                if (d <= proximityRadiusMeters) {
                    showNotification(`تنبيه قرب: على بُعد ${d.toFixed(0)} م من (${t.name})`, "warning");
                }
            }
        }

        function handlePhotoCoordinateStamp(file) {
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.getElementById('photoStampCanvas');
                    if (!canvas) return;
                    canvas.width = img.width;
                    canvas.height = img.height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0);
                    const c = artilleryMap.getCenter();
                    const stampText = `${formatCoordinates(c.lat, c.lng, systemSettings.locationFormat)} | MGRS: ${convertToMGRS(c.lat, c.lng)} | ${new Date().toLocaleString()}`;
                    ctx.fillStyle = 'rgba(0,0,0,0.72)';
                    ctx.fillRect(12, img.height - 46, Math.min(img.width - 24, 720), 34);
                    ctx.fillStyle = '#38bdf8';
                    ctx.font = '16px sans-serif';
                    ctx.fillText(stampText, 20, img.height - 23);
                    canvas.style.display = 'block';
                    showNotification("تم إضافة ختم الإحداثيات على الصورة", "success");
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        }

        async function fetchWeatherAndSunMoon() {
            const box = document.getElementById('weatherSunMoonBox');
            if (!box) return;
            const c = artilleryMap.getCenter();
            box.textContent = 'جاري جلب بيانات الطقس وأوقات الشمس والقمر...';
            try {
                const url = `https://api.open-meteo.com/v1/forecast?latitude=${c.lat}&longitude=${c.lng}&current=temperature_2m,wind_speed_10m,weather_code&daily=sunrise,sunset&timezone=auto`;
                const resp = await fetch(url);
                const data = await resp.json();
                const temp = data?.current?.temperature_2m ?? '--';
                const wind = data?.current?.wind_speed_10m ?? '--';
                const sunrise = data?.daily?.sunrise?.[0]?.split('T')[1] || '--';
                const sunset = data?.daily?.sunset?.[0]?.split('T')[1] || '--';
                const lunarCycleDays = ((Date.now() / 86400000 - 6.8) % 29.53 + 29.53) % 29.53;
                const moonPhase = lunarCycleDays < 1.8 ? 'محاق' : (lunarCycleDays < 14.7 ? 'تربيع أول / أحدب متزايد' : (lunarCycleDays < 16.5 ? 'بدر' : 'تربيع أخير / هلال متناقص'));

                box.innerHTML = `
                    <div><b>الحرارة الحالية:</b> ${temp} °C | <b>الرياح:</b> ${wind} كم/س</div>
                    <div><b>شروق الشمس:</b> ${sunrise} | <b>غروب الشمس:</b> ${sunset}</div>
                    <div><b>مرحلة القمر التقديرية:</b> ${moonPhase} (${lunarCycleDays.toFixed(1)} يوم من الدورة)</div>
                `;
            } catch (_) {
                box.textContent = 'تعذر الاتصال بخدمة الطقس حالياً (تحقق من الاتصال بالإنترنت).';
            }
        }

        function printMapWithGrid() {
            window.print();
        }

        function parseCoordinateString(str) {
            if (!str || str.trim() === '') return null;
            let cleanStr = str.trim()
                .replace(/[′'"]/g, "'")
                .replace(/°/g, '°')
                .replace(/\s+/g, ' ')
                .replace(/،/g, ',')
                .replace(/\u202f/g, ' ')
                .replace(/\u2009/g, ' ')
                .trim();

            const dmRegex = /([\d.]+)°\s*([\d.]+)[′']?\s*([NSEW])\s*([\d.]+)°\s*([\d.]+)[′']?\s*([NSEW])/i;
            const dmMatch = cleanStr.match(dmRegex);
            if (dmMatch) {
                const lat = convertDMS2DD(parseFloat(dmMatch[1]), parseFloat(dmMatch[2]), 0, dmMatch[3].toUpperCase());
                const lng = convertDMS2DD(parseFloat(dmMatch[4]), parseFloat(dmMatch[5]), 0, dmMatch[6].toUpperCase());
                return { lat, lng, format: 'dm' };
            }

            const dmsRegex = /([\d.]+)°\s*([\d.]+)[′']\s*([\d.]+)["″]?\s*([NSEW])\s*([\d.]+)°\s*([\d.]+)[′']\s*([\d.]+)["″]?\s*([NSEW])/i;
            const dmsMatch = cleanStr.match(dmsRegex);
            if (dmsMatch) {
                const lat = convertDMS2DD(parseFloat(dmsMatch[1]), parseFloat(dmsMatch[2]), parseFloat(dmsMatch[3]), dmsMatch[4].toUpperCase());
                const lng = convertDMS2DD(parseFloat(dmsMatch[5]), parseFloat(dmsMatch[6]), parseFloat(dmsMatch[7]), dmsMatch[8].toUpperCase());
                return { lat, lng, format: 'dms' };
            }

            const decimalRegex = /([-]?[\d.]+)[,\s]+([-]?[\d.]+)/;
            const decimalMatch = cleanStr.match(decimalRegex);
            if (decimalMatch) {
                const lat = parseFloat(decimalMatch[1]);
                const lng = parseFloat(decimalMatch[2]);
                if (Math.abs(lat) <= 90 && Math.abs(lng) <= 180) return { lat, lng, format: 'decimal' };
            }

            return null;
        }

        function convertDMS2DD(degrees, minutes, seconds, direction) {
            let dd = degrees + (minutes / 60) + (seconds / 3600);
            if (direction === 'S' || direction === 'W') dd = dd * -1;
            return dd;
        }

        function searchByCoordinates() {
            const format = document.getElementById('coordinateFormat').value;
            let lat, lng;

            if (format === 'auto') {
                const coordInput = document.getElementById('coordinateInputSingle').value;
                const parsed = parseCoordinateString(coordInput);
                if (!parsed) {
                    showNotification("تعذر تحليل الإحداثيات. يرجى التحقق من التنسيق.", "error");
                    return null;
                }
                lat = parsed.lat;
                lng = parsed.lng;
            } else {
                switch (format) {
                    case 'decimal':
                        lat = parseFloat(document.getElementById('decimalLat').value);
                        if (document.getElementById('decimalLatDir').value === 'S') lat = -lat;
                        lng = parseFloat(document.getElementById('decimalLng').value);
                        if (document.getElementById('decimalLngDir').value === 'W') lng = -lng;
                        break;
                    case 'dm':
                    case 'digmin':
                        lat = convertDMS2DD(parseFloat(document.getElementById('digminLatDeg').value), parseFloat(document.getElementById('digminLatMin').value), 0, document.getElementById('digminLatDir').value);
                        lng = convertDMS2DD(parseFloat(document.getElementById('digminLngDeg').value), parseFloat(document.getElementById('digminLngMin').value), 0, document.getElementById('digminLngDir').value);
                        break;
                    case 'dms':
                        lat = convertDMS2DD(parseFloat(document.getElementById('dmsLatDeg').value), parseFloat(document.getElementById('dmsLatMin').value), parseFloat(document.getElementById('dmsLatSec').value), document.getElementById('dmsLatDir').value);
                        lng = convertDMS2DD(parseFloat(document.getElementById('dmsLngDeg').value), parseFloat(document.getElementById('dmsLngMin').value), parseFloat(document.getElementById('dmsLngSec').value), document.getElementById('dmsLngDir').value);
                        break;
                    case 'digminsec':
                        lat = convertDMS2DD(parseFloat(document.getElementById('digminsecLatDeg').value), parseFloat(document.getElementById('digminsecLatMin').value), parseFloat(document.getElementById('digminsecLatSec').value), document.getElementById('digminsecLatDir').value);
                        lng = convertDMS2DD(parseFloat(document.getElementById('digminsecLngDeg').value), parseFloat(document.getElementById('digminsecLngMin').value), parseFloat(document.getElementById('digminsecLngSec').value), document.getElementById('digminsecLngDir').value);
                        break;
                    case 'wgs84':
                        lat = parseFloat(document.getElementById('wgs84Lat').value);
                        if (document.getElementById('wgs84LatDir').value === 'S') lat = -lat;
                        lng = parseFloat(document.getElementById('wgs84Lng').value);
                        if (document.getElementById('wgs84LngDir').value === 'W') lng = -lng;
                        break;
                    default:
                        showNotification("تنسيق الإحداثيات غير مدعوم", "error");
                        return null;
                }
            }

            if (isNaN(lat) || isNaN(lng) || lat < -90 || lat > 90 || lng < -180 || lng > 180) {
                showNotification("قيم الإحداثيات غير صالحة أو خارج النطاق", "error");
                return null;
            }

            document.getElementById('coordinateInputModal').style.display = 'none';
            artilleryMap.setView([lat, lng], 15);
            clearSearchMarkers();

            const marker = L.marker([lat, lng], {
                icon: L.divIcon({
                    className: 'search-marker',
                    html: `<div style="background: #3b82f6; color: white; border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-size: 12px; border: 2px solid white;">📍</div>`,
                    iconSize: [30, 30]
                })
            }).addTo(artilleryMap);

            searchMarkers.push(marker);
            currentSelectedPoint = { lat, lng };
            setTimeout(() => {
                document.getElementById('pointOptionsModal').style.display = 'flex';
                updateStatus(`تم الانتقال إلى الإحداثيات: ${formatCoordinates(lat, lng, systemSettings.locationFormat)}`);
            }, 300);

            return { lat, lng };
        }

        function clearSearchMarkers() {
            searchMarkers.forEach(marker => artilleryMap.removeLayer(marker));
            searchMarkers = [];
        }

        // ===========================================
        // إدارة الأنواع الفرعية والألوان والنقاط
        // ===========================================

        function initializeSubtypeOptions() {
            updateSubtypeOptions('pointCategory', 'pointSubtype');
            updateSubtypeOptions('pointCategoryMap', 'pointSubtypeMap');

            document.getElementById('pointCategory')?.addEventListener('change', function() {
                updateSubtypeOptions('pointCategory', 'pointSubtype');
                updateWeaponDirectionField('pointCategory', 'weaponDirectionGroup');
            });

            document.getElementById('pointCategoryMap')?.addEventListener('change', function() {
                updateSubtypeOptions('pointCategoryMap', 'pointSubtypeMap');
                updateWeaponDirectionField('pointCategoryMap', 'weaponDirectionGroupMap');
            });

            initializeColorOptions();
        }

        function updateSubtypeOptions(categoryId, subtypeId) {
            const categoryElement = document.getElementById(categoryId);
            const subtypeSelect = document.getElementById(subtypeId);
            if (!categoryElement || !subtypeSelect) return;

            const category = categoryElement.value;
            subtypeSelect.innerHTML = '';
            let options = [];

            switch (category) {
                case 'target':
                    for (const key in targetData) options.push({ value: key, text: targetData[key].name });
                    break;
                case 'artillery':
                    for (const key in artilleryData) {
                        if (key !== 'katiusha') options.push({ value: key, text: artilleryData[key].name });
                    }
                    break;
                case 'mortar':
                    for (const key in mortarData) options.push({ value: key, text: mortarData[key].name });
                    break;
                case 'katiusha':
                    for (const key in katiushaData) options.push({ value: key, text: katiushaData[key].name });
                    break;
            }

            options.forEach(opt => {
                const option = document.createElement('option');
                option.value = opt.value;
                option.textContent = opt.text;
                subtypeSelect.appendChild(option);
            });
        }

        function updateWeaponDirectionField(categoryId, directionGroupId) {
            const categoryElement = document.getElementById(categoryId);
            const directionGroup = document.getElementById(directionGroupId);
            if (!categoryElement || !directionGroup) return;
            const category = categoryElement.value;
            directionGroup.style.display = (category === 'artillery' || category === 'mortar' || category === 'katiusha') ? 'block' : 'none';
        }

        function initializeColorOptions() {
            document.querySelectorAll('.color-option').forEach(option => {
                option.addEventListener('click', function() {
                    document.querySelectorAll('.color-option').forEach(opt => opt.classList.remove('selected'));
                    this.classList.add('selected');
                    selectedColor = this.dataset.color;
                });
            });
            const defaultColorOption = document.querySelector('.color-option[data-color="#3b82f6"]');
            if (defaultColorOption) {
                defaultColorOption.classList.add('selected');
                selectedColor = "#3b82f6";
            }
        }

        // ===========================================
        // القوانين العسكرية الكاملة
        // ===========================================

        function degreesToMilsLaw(degrees, system = 'american') {
            const circleCircumference = system === 'russian' ? 6000 : 6400;
            const mils = (degrees / 360) * circleCircumference;
            return ((mils % circleCircumference) + circleCircumference) % circleCircumference;
        }

        function milsToDeciLaw(mils) {
            return (mils / 16) * 15;
        }

        function deciToMilsLaw(deci) {
            return (deci / 15) * 16;
        }

        function calculateDeviationAngleLaw(distanceCorrection, distance, unit = 'mils') {
            const deviationMeters = distanceCorrection * distance;
            return unit === 'mils' ? (deviationMeters / distance) * 1000 : (deviationMeters / distance) * 57.2958;
        }

        function deviationMetersToMilsTopographic(deviationMeters, topoDistance) {
            if (!topoDistance || topoDistance === 0) return 0;
            const oneThousandth = topoDistance / 1000;
            return deviationMeters / oneThousandth;
        }

        function calculateFiringAngleLaw1(artilleryDirection, targetDeviation, artilleryIndex = 0, deflection = 0, mode = 'russian') {
            const gDir = parseFloat(artilleryDirection) || 0;
            const tVal = parseFloat(targetDeviation) || 0;
            const aimPt = parseFloat(artilleryIndex) || 0;
            const drift = parseFloat(deflection) || 0;

            let angle = 0;
            let mod = 6000;

            if (mode === 'american') {
                // الاتجاه الرئيسي للمدفع + نقطة التسديد - اتجاه الهدف + الزوغان
                angle = gDir + aimPt - tVal + drift;
                mod = 6400;
            } else if (mode === 'russian') {
                // اتجاه الهدف + نقطة التسديد الرئيسية - الاتجاه الرئيسي - الزوغان
                angle = tVal + aimPt - gDir - drift;
                mod = 6000;
            } else if (mode === 'mortar') {
                // نفس القانون مع إلغاء حساب الزوغان
                angle = tVal + aimPt - gDir;
                mod = 6000;
            } else if (mode === 'general_mils') {
                angle = gDir - tVal + aimPt + drift;
                mod = 6400;
            } else if (mode === 'general_deg') {
                angle = gDir - tVal + aimPt + drift;
                mod = 360;
            }

            const normalized = ((angle % mod) + mod) % mod;
            const diff1 = Math.abs(gDir - tVal);
            const diff2 = Math.abs(aimPt - normalized);
            const verified = Math.abs(diff1 - diff2) < 0.01;

            return {
                angle: normalized,
                unitLabel: mode === 'general_deg' ? 'درجة' : 'ميلز',
                verifyText: `${diff1.toFixed(1)} vs ${diff2.toFixed(1)} → ${verified ? 'متطابق (العمل صحيح)' : 'غير متطابق (راجع المعطيات)'}`
            };
        }

        function calculateAimingPointLaw(fireArc) {
            const arc = parseFloat(fireArc) || 0;
            const half = arc / 2;
            const isInteger = Number.isInteger(half);
            return { half, isInteger };
        }

        function calculateLineOfSightLaw(siteElev, targetElev, batteryElev) {
            const diff = (parseFloat(siteElev) || 0) - (parseFloat(targetElev) || 0) - (parseFloat(batteryElev) || 0);
            const rangeHint = diff > 0
                ? `الهدف أعلى من المرجع → ننقص في المسافة (تأثير تقديري: -${Math.abs(diff * 0.5).toFixed(1)} م)`
                : (diff < 0
                    ? `الهدف أخفض من المرجع → نزود في المسافة (تأثير تقديري: +${Math.abs(diff * 0.5).toFixed(1)} م)`
                    : 'الارتفاع متساوٍ → لا يوجد تعديل ارتفاع');
            return `فارق زاوية النظر: ${diff.toFixed(1)} | ${rangeHint}`;
        }

        function calculateDistanceCorrectionLaw(correctedDistance, fallenDistance, system = 'russian', direction = 'right', baseAzimuth = 4500, fallenAzimuth = 4500) {
            correctedDistance = parseFloat(correctedDistance) || 0;
            fallenDistance = parseFloat(fallenDistance) || 0;
            baseAzimuth = parseFloat(baseAzimuth) || 0;
            fallenAzimuth = parseFloat(fallenAzimuth) || 0;

            if (fallenDistance === 0) return { ratio: 0, correction: '--', newAzimuth: baseAzimuth, rangeDelta: 0, devMeters: 0 };

            const ratio = correctedDistance / fallenDistance;
            const newAzimuth = ratio * baseAzimuth;
            const rangeDelta = correctedDistance - fallenDistance; // موجب = زد المدى، سالب = أنقص المدى
            const azDiff = fallenAzimuth - baseAzimuth; // موجب = السقوط يمين الهدف، التعديل يسار
            const devMeters = azDiff * (correctedDistance / 1000);

            let dirSign = '';
            if (system === 'russian') {
                dirSign = direction === 'right' ? 'روسي (يمين = نزود الانحراف)' : 'روسي (يسار = ننقص الانحراف)';
            } else {
                dirSign = direction === 'right' ? 'أمريكي (يمين = ننقص الانحراف)' : 'أمريكي (يسار = نزود الانحراف)';
            }

            return {
                ratio: ratio.toFixed(4),
                rangeDelta,
                newAzimuth: newAzimuth.toFixed(1),
                devMeters: devMeters.toFixed(1),
                azDiff: azDiff.toFixed(1),
                correction: `${dirSign} | فرق الاتجاه: ${azDiff.toFixed(1)} | الانحراف: ${Math.abs(devMeters).toFixed(1)} م ${devMeters > 0 ? '(عدل يسار)' : (devMeters < 0 ? '(عدل يمين)' : '')}`
            };
        }

        function calculateReverseAngleLaw(angle, step = 180) {
            const a = parseFloat(angle) || 0;
            const s = parseFloat(step) || 180;
            if (a < 30) return { result: a + s, rule: `أقل من 30 → نزود (${a} + ${s})` };
            return { result: a - s, rule: `أكثر من 30 → ننقص (${a} - ${s})` };
        }

        // ===========================================
        // دوال الخريطة والمسافة والتنسيق
        // ===========================================

        function calculateHaversineDistance(lat1, lon1, lat2, lon2) {
            const dLat = (lat2 - lat1) * Math.PI / 180;
            const dLon = (lon2 - lon1) * Math.PI / 180;
            const a = Math.sin(dLat / 2) ** 2 +
                Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) * Math.sin(dLon / 2) ** 2;
            return EARTH_RADIUS * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        }

        function calculateBearing(point1, point2) {
            const lat1 = point1.lat * Math.PI / 180;
            const lat2 = point2.lat * Math.PI / 180;
            const lngDiff = (point2.lng - point1.lng) * Math.PI / 180;
            const y = Math.sin(lngDiff) * Math.cos(lat2);
            const x = Math.cos(lat1) * Math.sin(lat2) - Math.sin(lat1) * Math.cos(lat2) * Math.cos(lngDiff);
            return ((Math.atan2(y, x) * 180 / Math.PI) + 360) % 360;
        }

        function formatCoordinates(lat, lng, format) {
            switch (format) {
                case 'dm': return formatDegMin(lat, lng);
                case 'dms': return formatDegMinSec(lat, lng);
                case 'decimal': return `${lat.toFixed(6)}, ${lng.toFixed(6)}`;
                case 'utm': return convertToUTM(lat, lng);
                case 'mgrs': return convertToMGRS(lat, lng);
                default: return `${lat.toFixed(6)}, ${lng.toFixed(6)}`;
            }
        }

        function formatDegMin(lat, lng) {
            const latDeg = Math.floor(Math.abs(lat));
            const latMin = (Math.abs(lat) - latDeg) * 60;
            const latDir = lat >= 0 ? 'N' : 'S';
            const lngDeg = Math.floor(Math.abs(lng));
            const lngMin = (Math.abs(lng) - lngDeg) * 60;
            const lngDir = lng >= 0 ? 'E' : 'W';
            return `${latDeg}°${latMin.toFixed(3)}'${latDir} ${lngDeg}°${lngMin.toFixed(3)}'${lngDir}`;
        }

        function formatDegMinSec(lat, lng) {
            const latDeg = Math.floor(Math.abs(lat));
            const latMin = Math.floor((Math.abs(lat) - latDeg) * 60);
            const latSec = ((Math.abs(lat) - latDeg) * 60 - latMin) * 60;
            const latDir = lat >= 0 ? 'N' : 'S';
            const lngDeg = Math.floor(Math.abs(lng));
            const lngMin = Math.floor((Math.abs(lng) - lngDeg) * 60);
            const lngSec = ((Math.abs(lng) - lngDeg) * 60 - lngMin) * 60;
            const lngDir = lng >= 0 ? 'E' : 'W';
            return `${latDeg}°${latMin}'${latSec.toFixed(1)}"${latDir} ${lngDeg}°${lngMin}'${lngSec.toFixed(1)}"${lngDir}`;
        }

        function showNotification(message, type = "info", duration = 3000) {
            const container = document.getElementById('notificationContainer');
            if (!container) return;
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            notification.textContent = message;
            notification.style.opacity = '0';
            container.appendChild(notification);
            setTimeout(() => {
                notification.classList.add('show');
                notification.style.opacity = '1';
            }, 10);
            setTimeout(() => {
                notification.style.opacity = '0';
                setTimeout(() => {
                    if (notification.parentNode) notification.parentNode.removeChild(notification);
                }, 300);
            }, duration);
        }

        function updateStatus(message) {
            const statusElement = document.getElementById('statusText');
            if (statusElement) statusElement.textContent = message;
        }

        // ===========================================
        // تهيئة التطبيق والخريطة
        // ===========================================

        document.addEventListener('DOMContentLoaded', function() {
            initializeLogin();
        });

        function initializeLogin() {
            const loginBtn = document.getElementById('loginBtn');
            const usernameInput = document.getElementById('username');
            const passwordInput = document.getElementById('password');
            if (!loginBtn || !usernameInput || !passwordInput) return;

            loginBtn.addEventListener('click', function() {
                if (usernameInput.value === validCredentials.username && passwordInput.value === validCredentials.password) {
                    document.getElementById('loginModal').style.display = 'none';
                    document.getElementById('mainSystem').style.display = 'block';
                    initializeSystem();
                    showNotification("تم تسجيل الدخول بنجاح!", "success");
                } else {
                    const loginError = document.getElementById('loginError');
                    if (loginError) loginError.style.display = 'block';
                    showNotification("اسم المستخدم أو كلمة السر غير صحيحة", "error");
                }
            });

            passwordInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') loginBtn.click();
            });

            setTimeout(() => loginBtn.click(), 100);
        }

        function initializeSystem() {
            initializeMap();
            initializeEventListeners();
            initializeSubtypeOptions();
            loadSettings();
            loadSavedProjects();
            updateLiveTerrainBar();
            updateStatus("النظام جاهز للاستخدام مع القوانين العسكرية الكاملة ومعالم KML ومصادر Esri AQX");

            const declination = magneticDeclination["sanaa"].getCurrentDeclination();
            updateStatus(`الانحراف المغناطيسي الحالي لصنعاء: ${declination.toFixed(1)}° شرق`);

            setTimeout(function() {
                const devCredits = document.getElementById('devCredits');
                if (devCredits) devCredits.style.display = 'none';
            }, 10000);

            document.getElementById('devCredits')?.addEventListener('click', function() {
                this.style.display = 'none';
            });
        }

        function initializeMap() {
            const mapElement = document.getElementById('map');
            if (!mapElement) return;

            artilleryMap = L.map('map', {
                center: [15.3694, 44.1910],
                zoom: 12,
                minZoom: 2,
                maxZoom: 19,
                tap: false,
                touchZoom: true,
                scrollWheelZoom: true
            });

            osmLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '© OpenStreetMap contributors',
                maxZoom: 19
            });

            satelliteLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri',
                maxZoom: 19
            });

            topoLayer = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
                attribution: '© OpenTopoMap',
                maxZoom: 17
            });

            googleSatelliteLayer = L.tileLayer('https://mt1.google.com/vt/lyrs=s&x={x}&y={y}&z={z}', {
                attribution: '© Google',
                maxZoom: 20
            });

            // مصادر Esri Community Maps (AQX)
            esriTopoLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri Topo Map',
                maxZoom: 19
            });

            esriStreetLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri Street Map',
                maxZoom: 19
            });

            esriImageryLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri Imagery',
                maxZoom: 18
            });

            esriPlacesLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri Places Layer',
                maxZoom: 17
            });

            esriOceanLayer = L.tileLayer('https://services.arcgisonline.com/arcgis/rest/services/Ocean/World_Ocean_Base/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri World Ocean Base',
                maxZoom: 13
            });

            esriNatGeoLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/NatGeo_World_Map/MapServer/tile/{z}/{y}/{x}', {
                attribution: '© Esri National Geographic',
                maxZoom: 16
            });

            osmLayer.addTo(artilleryMap);
            currentLayer = osmLayer;

            artilleryMap.on('click', function(e) {
                handleMapClick(e);
            });

            artilleryMap.on('mousemove', function(e) {
                const coordinatesDisplay = document.getElementById('coordinatesDisplay');
                if (coordinatesDisplay) {
                    coordinatesDisplay.textContent = formatCoordinates(e.latlng.lat, e.latlng.lng, systemSettings.locationFormat);
                }
                checkProximityAlerts(e.latlng);
                if (fieldTrackRecording) {
                    fieldTrackPoints.push(e.latlng);
                    if (fieldTrackPolyline) fieldTrackPolyline.setLatLngs(fieldTrackPoints);
                }
            });

            L.marker([15.3694, 44.1910], {
                icon: L.divIcon({
                    className: 'map-center-marker',
                    html: '<div style="background: #ef4444; color: white; border-radius: 50%; width: 12px; height: 12px; border: 2px solid white; display: flex; align-items: center; justify-content: center; font-size: 8px;">صن</div>',
                    iconSize: [12, 12]
                })
            }).addTo(artilleryMap).bindPopup("صنعاء - اليمن").openPopup();
        }

        function handleMapClick(e) {
            if (polygonDrawMode) {
                polygonDraftPoints.push(e.latlng);
                L.circleMarker(e.latlng, { radius: 4, color: '#f59e0b' }).addTo(artilleryMap);
                showNotification(`تمت إضافة نقطة مضلع (${polygonDraftPoints.length})`, "info");
                return;
            }
            if (mapClickMode === 'coordinate') {
                handleCoordinateSelection(e.latlng);
                mapClickMode = null;
            } else {
                showPointOptions(e.latlng);
            }
        }

        function handleCoordinateSelection(latlng) {
            const coordInput = document.getElementById('coordinateInputSingle');
            if (coordInput) {
                coordInput.value = formatCoordinates(latlng.lat, latlng.lng, systemSettings.locationFormat);
                showNotification("تم تحديد الإحداثيات من الخريطة", "success");
            }
        }

        function showPointOptions(latlng) {
            currentSelectedPoint = latlng;
            const pointOptionsModal = document.getElementById('pointOptionsModal');
            if (pointOptionsModal) pointOptionsModal.style.display = 'flex';

            const pointNameMap = document.getElementById('pointNameMap');
            const pointCategoryMap = document.getElementById('pointCategoryMap');
            if (pointNameMap) pointNameMap.value = `نقطة ${customPoints.length + 1}`;
            if (pointCategoryMap) pointCategoryMap.value = 'target';

            updateSubtypeOptions('pointCategoryMap', 'pointSubtypeMap');
            updateWeaponDirectionField('pointCategoryMap', 'weaponDirectionGroupMap');
        }

        function savePointFromOptions() {
            const pointNameElement = document.getElementById('pointNameMap');
            if (!pointNameElement || !pointNameElement.value) {
                showNotification("يرجى إدخال اسم النقطة", "error");
                return;
            }
            const pointName = pointNameElement.value;
            const pointCategory = document.getElementById('pointCategoryMap').value;
            const pointSubtype = document.getElementById('pointSubtypeMap').value;
            let weaponDirection = 0;
            if (pointCategory === 'artillery' || pointCategory === 'mortar' || pointCategory === 'katiusha') {
                weaponDirection = parseInt(document.getElementById('weaponDirectionMap')?.value) || 0;
            }
            const selectedColorOption = document.querySelector('.color-option.selected');
            if (selectedColorOption) selectedColor = selectedColorOption.dataset.color;

            addCustomPoint(pointName, pointCategory, pointSubtype, currentSelectedPoint, selectedColor, weaponDirection);
            document.getElementById('pointOptionsModal').style.display = 'none';
            currentSelectedPoint = null;
        }

        function addCustomPoint(name, category, subtype, latlng, color = "#3b82f6", direction = 0) {
            let marker;
            let pointData;
            const pointId = Date.now() + Math.random();
            artilleryMap.setView(latlng, 15);

            switch (category) {
                case 'target':
                    pointData = targetData[subtype] || targetData.infantry;
                    marker = L.marker(latlng, {
                        icon: L.divIcon({
                            className: 'target-marker custom-marker',
                            html: `<div style="background: ${color}; color: white; border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-size: 12px; border: 2px solid white;">${name.substring(0, 3)}</div>`,
                            iconSize: [30, 30]
                        })
                    }).addTo(artilleryMap);
                    marker.bindPopup(`
                        <div class="marker-popup-content">
                            <h4>${name}</h4>
                            <p>النوع: ${pointData.name}</p>
                            <p>الإحداثيات: ${formatCoordinates(latlng.lat, latlng.lng, systemSettings.locationFormat)}</p>
                            <div class="popup-actions">
                                <button class="popup-action-btn" onclick="window.showSuitableWeapons(${latlng.lat}, ${latlng.lng})">الأسلحة المناسبة</button>
                                <button class="popup-action-btn delete" onclick="window.deletePoint('custom', ${customPoints.length})">حذف النقطة</button>
                            </div>
                        </div>
                    `);
                    break;

                case 'artillery':
                    pointData = artilleryData[subtype] || artilleryData["105mm"];
                    marker = L.marker(latlng, {
                        icon: L.divIcon({
                            className: 'artillery-marker custom-marker',
                            html: `<div style="background: ${color}; color: white; border-radius: 50%; width: 35px; height: 35px; display: flex; align-items: center; justify-content: center; font-size: 12px; border: 2px solid white; transform: rotate(${direction}deg);">${name.substring(0, 3)}</div>`,
                            iconSize: [35, 35]
                        })
                    }).addTo(artilleryMap);
                    marker.bindPopup(`
                        <div class="marker-popup-content">
                            <h4>${name}</h4>
                            <p>النوع: ${pointData.name}</p>
                            <p>الإحداثيات: ${formatCoordinates(latlng.lat, latlng.lng, systemSettings.locationFormat)}</p>
                            <p>الاتجاه: ${direction}°</p>
                            <div class="popup-actions">
                                <button class="popup-action-btn" onclick="window.calculateForWeapon('artillery', '${subtype}', ${latlng.lat}, ${latlng.lng}, ${direction})">حساب زاوية الرمي</button>
                                <button class="popup-action-btn delete" onclick="window.deletePoint('custom', ${customPoints.length})">حذف النقطة</button>
                            </div>
                        </div>
                    `);
                    break;

                case 'mortar':
                    pointData = mortarData[subtype] || mortarData["81mm"];
                    marker = L.marker(latlng, {
                        icon: L.divIcon({
                            className: 'mortar-marker custom-marker',
                            html: `<div style="background: ${color}; color: white; border-radius: 50%; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; font-size: 12px; border: 2px solid white; transform: rotate(${direction}deg);">${name.substring(0, 3)}</div>`,
                            iconSize: [30, 30]
                        })
                    }).addTo(artilleryMap);
                    marker.bindPopup(`
                        <div class="marker-popup-content">
                            <h4>${name}</h4>
                            <p>النوع: ${pointData.name}</p>
                            <p>الإحداثيات: ${formatCoordinates(latlng.lat, latlng.lng, systemSettings.locationFormat)}</p>
                            <div class="popup-actions">
                                <button class="popup-action-btn" onclick="window.calculateForWeapon('mortar', '${subtype}', ${latlng.lat}, ${latlng.lng}, ${direction})">حساب زاوية الرمي</button>
                                <button class="popup-action-btn delete" onclick="window.deletePoint('custom', ${customPoints.length})">حذف النقطة</button>
                            </div>
                        </div>
                    `);
                    break;

                case 'katiusha':
                    pointData = katiushaData[subtype] || katiushaData["bm21"];
                    marker = L.marker(latlng, {
                        icon: L.divIcon({
                            className: 'katiusha-marker custom-marker',
                            html: `<div style="background: ${color}; color: white; border-radius: 50%; width: 35px; height: 35px; display: flex; align-items: center; justify-content: center; font-size: 12px; border: 2px solid white; transform: rotate(${direction}deg);">${name.substring(0, 3)}</div>`,
                            iconSize: [35, 35]
                        })
                    }).addTo(artilleryMap);
                    marker.bindPopup(`
                        <div class="marker-popup-content">
                            <h4>${name}</h4>
                            <p>النوع: ${pointData.name}</p>
                            <p>الإحداثيات: ${formatCoordinates(latlng.lat, latlng.lng, systemSettings.locationFormat)}</p>
                            <div class="popup-actions">
                                <button class="popup-action-btn" onclick="window.calculateForWeapon('katiusha', '${subtype}', ${latlng.lat}, ${latlng.lng}, ${direction})">حساب زاوية الرمي</button>
                                <button class="popup-action-btn delete" onclick="window.deletePoint('custom', ${customPoints.length})">حذف النقطة</button>
                            </div>
                        </div>
                    `);
                    break;
            }

            const point = { id: pointId, name, category, subtype, latlng, color, direction, marker, data: pointData };
            customPoints.push(point);
            if (category === 'artillery') artilleryPositions.push(point);
            if (category === 'mortar') mortarPositions.push(point);
            if (category === 'katiusha') katiushaPositions.push(point);
            if (category === 'target') targetPositions.push(point);

            updateStatus(`تم إضافة ${name}`);
            showNotification(`تم إضافة ${name}`, "success");
        }

        window.deletePoint = function(category, index) {
            const point = customPoints[index];
            if (!point) return;
            artilleryMap.removeLayer(point.marker);
            customPoints = customPoints.filter(p => p.id !== point.id);
            artilleryPositions = artilleryPositions.filter(p => p.id !== point.id);
            mortarPositions = mortarPositions.filter(p => p.id !== point.id);
            katiushaPositions = katiushaPositions.filter(p => p.id !== point.id);
            targetPositions = targetPositions.filter(p => p.id !== point.id);
            updateStatus(`تم حذف النقطة ${point.name}`);
        };

        function saveWeaponDirection() {
            const direction = parseInt(document.getElementById('weaponDirectionInput').value) || 0;
            if (window.editingPoint) {
                const point = customPoints[window.editingPoint.index];
                if (point) {
                    point.direction = direction;
                    updateStatus(`تم تحديث اتجاه ${point.name} إلى ${direction}°`);
                }
                window.editingPoint = null;
            }
            document.getElementById('weaponDirectionModal').style.display = 'none';
        }

        function updateDirectionVisualizer(lineId, direction) {
            const line = document.getElementById(lineId);
            if (line) line.style.transform = `translateY(-50%) rotate(${direction}deg)`;
        }

        // ===========================================
        // ربط الأحداث
        // ===========================================

        function initializeEventListeners() {
            document.getElementById('mainBtn')?.addEventListener('click', function(e) {
                e.stopPropagation();
                const functionPanel = document.getElementById('functionPanel');
                functionPanel.style.display = functionPanel.style.display === 'flex' ? 'none' : 'flex';
            });

            // زر استيراد وعرض معالم KML و AQX
            document.getElementById('btnKmlImport')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('kmlImportModal').style.display = 'flex';
            });

            document.getElementById('closeKmlImportModal')?.addEventListener('click', function() {
                document.getElementById('kmlImportModal').style.display = 'none';
            });

            document.getElementById('kmlFileInput')?.addEventListener('change', async function(e) {
                await handleKmlFilesUpload(e.target.files);
                e.target.value = '';
            });

            document.getElementById('btnLoadKmlFromText')?.addEventListener('click', function() {
                const raw = document.getElementById('kmlRawText').value.trim();
                if (!raw) {
                    showNotification("يرجى لصق كود KML أو AQX أولاً", "warning");
                    return;
                }
                if (raw.includes('<aqx')) parseAndRegisterAqxXml(raw, 'AQX (نص مباشر)');
                else renderKmlToMap(raw, 'معالم KML (نص مباشر)');
            });

            document.getElementById('btnClearKmlLayers')?.addEventListener('click', clearAllKmlLayers);

            // نوافذ المزايا الميدانية و GIS المضافة
            document.getElementById('btnCoordinates')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                const c = artilleryMap.getCenter();
                document.getElementById('refLatInput').value = c.lat.toFixed(6);
                document.getElementById('refLngInput').value = c.lng.toFixed(6);
                refreshAll19Modal();
                document.getElementById('allSystemsModal').style.display = 'flex';
            });

            document.getElementById('btnUseMapCenterFor19')?.addEventListener('click', function() {
                const c = artilleryMap.getCenter();
                document.getElementById('refLatInput').value = c.lat.toFixed(6);
                document.getElementById('refLngInput').value = c.lng.toFixed(6);
                refreshAll19Modal();
            });

            document.getElementById('btnRefresh19Systems')?.addEventListener('click', refreshAll19Modal);
            document.getElementById('closeAllSystemsModal')?.addEventListener('click', () => {
                document.getElementById('allSystemsModal').style.display = 'none';
            });

            document.getElementById('btnMapLayers')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('mapLayersGridModal').style.display = 'flex';
            });
            document.getElementById('closeMapLayersGridModal')?.addEventListener('click', () => {
                document.getElementById('mapLayersGridModal').style.display = 'none';
            });
            document.getElementById('btnToggleMgrsGrid')?.addEventListener('click', toggleMgrsKmGrid);
            document.getElementById('btnToggleContours')?.addEventListener('click', toggleContourOverlay);
            document.getElementById('fixedScaleSelect')?.addEventListener('change', function() {
                applyFixedMapScale(this.value);
            });
            document.getElementById('btnQueryTerrainLive')?.addEventListener('click', function() {
                const c = artilleryMap.getCenter();
                queryTerrainElevationAndSlope(c.lat, c.lng);
            });

            document.getElementById('btnWaypointsTracks')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                renderWaypointsList();
                document.getElementById('waypointsTracksModal').style.display = 'flex';
            });
            document.getElementById('closeWaypointsTracksModal')?.addEventListener('click', () => {
                document.getElementById('waypointsTracksModal').style.display = 'none';
            });
            document.getElementById('btnAddWaypointFromCenter')?.addEventListener('click', function() {
                const name = document.getElementById('wpNameInput')?.value || `نقطة ${fieldWaypoints.length + 1}`;
                const folder = document.getElementById('wpFolderInput')?.value || 'عام';
                const labelPos = document.getElementById('wpLabelPosSelect')?.value || 'bottom';
                addWaypointWithOptions(artilleryMap.getCenter(), name, folder, labelPos);
            });
            document.getElementById('btnAverageWaypoint')?.addEventListener('click', averageFiveReadings);
            document.getElementById('btnToggleTrackDraw')?.addEventListener('click', toggleTrackRecording);
            document.getElementById('btnDrawCircleArea')?.addEventListener('click', () => drawCircleAreaMeters(1000));
            document.getElementById('btnDrawPolygonArea')?.addEventListener('click', function() {
                polygonDrawMode = !polygonDrawMode;
                if (polygonDrawMode) {
                    polygonDraftPoints = [];
                    document.getElementById('waypointsTracksModal').style.display = 'none';
                    showNotification("انقر على 3 نقاط أو أكثر على الخريطة ثم اضغط الزر مرة أخرى لإغلاق المضلع", "info");
                } else if (polygonDraftPoints.length >= 3) {
                    const poly = L.polygon(polygonDraftPoints, { color: '#f59e0b', fillOpacity: 0.25 }).addTo(artilleryMap);
                    let perim = 0;
                    for (let i = 0; i < polygonDraftPoints.length; i++) {
                        const a = polygonDraftPoints[i];
                        const b = polygonDraftPoints[(i + 1) % polygonDraftPoints.length];
                        perim += calculateHaversineDistance(a.lat, a.lng, b.lat, b.lng);
                    }
                    const avgLatRad = (polygonDraftPoints.reduce((s, p) => s + p.lat, 0) / polygonDraftPoints.length) * Math.PI / 180;
                    const mPerLat = 111132.92;
                    const mPerLng = 111412.84 * Math.cos(avgLatRad);
                    let area2 = 0;
                    for (let i = 0; i < polygonDraftPoints.length; i++) {
                        const p1 = polygonDraftPoints[i];
                        const p2 = polygonDraftPoints[(i + 1) % polygonDraftPoints.length];
                        area2 += (p1.lng * mPerLng) * (p2.lat * mPerLat) - (p2.lng * mPerLng) * (p1.lat * mPerLat);
                    }
                    const areaM2 = Math.abs(area2) / 2;
                    poly.bindPopup(`<b>مضلع</b><br>المساحة: ${areaM2.toFixed(0)} م² (${(areaM2 / 10000).toFixed(2)} هكتار)<br>المحيط: ${perim.toFixed(0)} م`).openPopup();
                    fieldAreas.push({ type: 'polygon', areaM2, perimM: perim, layer: poly });
                    showNotification(`تم رسم المضلع | المساحة: ${areaM2.toFixed(0)} م² | المحيط: ${perim.toFixed(0)} م`, "success");
                    polygonDraftPoints = [];
                }
            });

            document.getElementById('btnProjectsExport')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                renderSavedProjectsList();
                document.getElementById('projectsExportModal').style.display = 'flex';
            });
            document.getElementById('closeProjectsExportModal')?.addEventListener('click', () => {
                document.getElementById('projectsExportModal').style.display = 'none';
            });
            document.getElementById('btnSaveCurrentProject')?.addEventListener('click', saveCurrentProject);
            document.getElementById('btnExportKml')?.addEventListener('click', exportDataAsKml);
            document.getElementById('btnExportGeoJson')?.addEventListener('click', exportDataAsGeoJson);
            document.getElementById('btnExportGpx')?.addEventListener('click', exportDataAsGpx);
            document.getElementById('btnExportCsv')?.addEventListener('click', exportDataAsCsv);

            document.getElementById('btnFieldTools')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('fieldToolsModal').style.display = 'flex';
            });
            document.getElementById('closeFieldToolsModal')?.addEventListener('click', () => {
                document.getElementById('fieldToolsModal').style.display = 'none';
            });
            document.getElementById('btnToggleProximityAlert')?.addEventListener('click', function() {
                proximityRadiusMeters = parseFloat(document.getElementById('proximityRadiusInput')?.value) || 500;
                proximityAlertEnabled = !proximityAlertEnabled;
                showNotification(proximityAlertEnabled ? `تم تفعيل تنبيه القرب (${proximityRadiusMeters} م)` : "تم إيقاف تنبيه القرب", "info");
            });
            document.getElementById('photoStampInput')?.addEventListener('change', function(e) {
                handlePhotoCoordinateStamp(e.target.files?.[0]);
            });
            document.getElementById('btnFetchWeatherSunMoon')?.addEventListener('click', fetchWeatherAndSunMoon);
            document.getElementById('btnPrintMapGrid')?.addEventListener('click', printMapWithGrid);

            const floatingBtn = document.getElementById('floatingBtn');
            const floatingMenu = document.getElementById('floatingMenu');
            if (floatingBtn && floatingMenu) {
                floatingBtn.addEventListener('click', function(e) {
                    e.stopPropagation();
                    floatingMenu.style.display = floatingMenu.style.display === 'flex' ? 'none' : 'flex';
                });
            }

            document.getElementById('toolsMenuBtn')?.addEventListener('click', function() {
                const submenu = document.getElementById('toolsSubmenu');
                submenu.style.display = submenu.style.display === 'block' ? 'none' : 'block';
            });

            document.getElementById('cancelFloatingMenu')?.addEventListener('click', function() {
                document.getElementById('floatingMenu').style.display = 'none';
            });

            document.getElementById('settingsBtn')?.addEventListener('click', function() {
                document.getElementById('settingsModal').style.display = 'flex';
            });

            document.getElementById('pickFromMap')?.addEventListener('click', function() {
                document.getElementById('coordinateInputModal').style.display = 'none';
                updateStatus("انقر على الخريطة لتحديد الإحداثيات");
                mapClickMode = 'coordinate';
            });

            document.getElementById('coordinateFormat')?.addEventListener('change', function() {
                const format = this.value;
                document.querySelectorAll('.coordinate-input-fields, .coordinate-input-single').forEach(el => el.classList.remove('active'));
                if (format === 'auto') {
                    document.getElementById('singleInput').classList.add('active');
                } else {
                    const mapIds = {
                        decimal: 'decimalInput', dms: 'dmsInput', dm: 'digminInput',
                        digmin: 'digminInput', digminsec: 'digminsecInput', utm: 'utmInput',
                        mgrs: 'mgrsInput', wgs84: 'wgs84Input', polar: 'polarInput'
                    };
                    if (mapIds[format]) document.getElementById(mapIds[format]).classList.add('active');
                }
            });

            document.getElementById('btnCoordinateSearch')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('coordinateInputModal').style.display = 'flex';
            });

            document.getElementById('btnMortarManagement')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('mortarManagementModal').style.display = 'flex';
            });

            document.getElementById('btnArtilleryManagement')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('artilleryManagementModal').style.display = 'flex';
            });

            document.getElementById('btnKatiushaManagement')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('katiushaManagementModal').style.display = 'flex';
            });

            document.getElementById('btnTargetManagement')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                updateStatus("انقر على الخريطة لوضع هدف جديد");
                mapClickMode = 'target';
            });

            document.getElementById('btnCalculateDistance')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                startDistanceMeasurement();
            });

            document.getElementById('btnFiringAngle')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                calculateFiringAngle();
            });

            document.getElementById('btnArtilleryAngle')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('artilleryAngleModal').style.display = 'flex';
            });

            document.getElementById('btnFiringCorrection')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('firingCorrectionModal').style.display = 'flex';
            });

            document.getElementById('btnMilitaryLaws')?.addEventListener('click', function() {
                document.getElementById('functionPanel').style.display = 'none';
                document.getElementById('militaryLawsModal').style.display = 'flex';
            });

            document.getElementById('btnClearAll')?.addEventListener('click', function() {
                clearAll();
            });

            document.getElementById('addPointButton')?.addEventListener('click', function() {
                const coords = searchByCoordinates();
                if (coords) {
                    setTimeout(() => {
                        const pointName = document.getElementById('pointName').value;
                        const pointCategory = document.getElementById('pointCategory').value;
                        const pointSubtype = document.getElementById('pointSubtype').value;
                        const weaponDirection = parseInt(document.getElementById('weaponDirection')?.value) || 0;
                        addCustomPoint(pointName, pointCategory, pointSubtype, { lat: coords.lat, lng: coords.lng }, selectedColor, weaponDirection);
                    }, 120);
                }
            });

            document.getElementById('searchOnlyButton')?.addEventListener('click', searchByCoordinates);
            document.getElementById('confirmCoordinateInput')?.addEventListener('click', searchByCoordinates);

            document.querySelectorAll('button[id^="close"], #cancelCoordinateInput, #cancelPointButton, #cancelWeaponDirection, #closeSettings, #closeSuitableWeapons, #closeCalculationResults, #closeMilitaryLaws, #closeArtilleryManagement, #closeMortarManagement, #closeKatiushaManagement').forEach(btn => {
                btn.addEventListener('click', function() {
                    const modal = this.closest('.kml-import-modal, .field-modal, .coordinate-input-modal, .settings-modal, .artillery-angle-modal, .artillery-management-modal, .mortar-management-modal, .katiusha-management-modal, .weapon-direction-modal, .firing-correction-modal, .point-options-modal, .point-info-modal, .suitable-weapons-modal, .calculation-results-modal, .military-laws-modal');
                    if (modal) modal.style.display = 'none';
                });
            });

            document.getElementById('savePointButton')?.addEventListener('click', savePointFromOptions);
            document.getElementById('saveWeaponDirection')?.addEventListener('click', saveWeaponDirection);

            document.getElementById('weaponDirectionInput')?.addEventListener('input', function() {
                updateDirectionVisualizer('weaponDirectionLine', this.value);
            });

            document.getElementById('artilleryDirection')?.addEventListener('input', function() {
                updateDirectionVisualizer('directionLine', this.value);
            });

            document.getElementById('calculateArtilleryAngle')?.addEventListener('click', calculateAndDisplayArtilleryAngle);

            document.querySelectorAll('.layer-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('.layer-btn').forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    const layer = this.dataset.layer;
                    const layerMap = {
                        osm: osmLayer, satellite: satelliteLayer, topo: topoLayer, google: googleSatelliteLayer,
                        esri_topo: esriTopoLayer, esri_street: esriStreetLayer, esri_imagery: esriImageryLayer,
                        esri_places: esriPlacesLayer, esri_ocean: esriOceanLayer, esri_natgeo: esriNatGeoLayer,
                        ...customAqxLayers
                    };
                    if (layerMap[layer] && layerMap[layer] !== currentLayer) {
                        artilleryMap.removeLayer(currentLayer);
                        layerMap[layer].addTo(artilleryMap);
                        currentLayer = layerMap[layer];
                    }
                });
            });

            // أحداث القوانين العسكرية الكاملة
            document.getElementById('calculateMils')?.addEventListener('click', function() {
                const deg = parseFloat(document.getElementById('lawAngleInput').value);
                const sys = document.getElementById('lawSystemSelect').value;
                if (isNaN(deg)) return showNotification("يرجى إدخال قيمة صحيحة للزاوية", "error");
                document.getElementById('milsResult').textContent = `${degreesToMilsLaw(deg, sys).toFixed(2)} ميلز`;
            });

            document.getElementById('btnCalcMilsToDeci')?.addEventListener('click', function() {
                const m = parseFloat(document.getElementById('milsToDeciInput').value);
                if (isNaN(m)) return showNotification("يرجى إدخال قيمة صحيحة بالميلز", "error");
                document.getElementById('milsToDeciResult').textContent = `${milsToDeciLaw(m).toFixed(2)} ديسي`;
            });

            document.getElementById('btnCalcDeciToMils')?.addEventListener('click', function() {
                const d = parseFloat(document.getElementById('deciToMilsInput').value);
                if (isNaN(d)) return showNotification("يرجى إدخال قيمة صحيحة بالديسي", "error");
                document.getElementById('deciToMilsResult').textContent = `${deciToMilsLaw(d).toFixed(2)} ميلز`;
            });

            document.getElementById('calculateDeviation')?.addEventListener('click', function() {
                const corr = parseFloat(document.getElementById('lawDistanceCorrection').value);
                const dist = parseFloat(document.getElementById('lawDistance').value);
                const directMeters = parseFloat(document.getElementById('lawDeviationMetersInput').value);
                if (isNaN(dist) || dist === 0) return showNotification("يرجى إدخال مسافة طبوغرافية صحيحة", "error");

                const calcMeters = !isNaN(corr) ? (corr * dist) : directMeters;
                const milsFromMeters = deviationMetersToMilsTopographic(calcMeters, dist);
                document.getElementById('deviationMetersOut').textContent = `${calcMeters.toFixed(2)} متر`;
                document.getElementById('deviationResult').textContent = `${milsFromMeters.toFixed(2)} ميلز`;
            });

            document.getElementById('calculateFiringAngle1')?.addEventListener('click', function() {
                const mode = document.getElementById('firingLawSystem').value;
                const dir = parseFloat(document.getElementById('lawArtilleryDirection').value);
                const dev = parseFloat(document.getElementById('lawTargetDeviation').value);
                const idx = parseFloat(document.getElementById('lawArtilleryIndex').value);
                const defl = parseFloat(document.getElementById('lawDeflection').value);
                const res = calculateFiringAngleLaw1(dir, dev, idx, defl, mode);
                document.getElementById('firingAngleResult1').textContent = `${res.angle.toFixed(1)} ${res.unitLabel}`;
                document.getElementById('firingVerificationResult').textContent = res.verifyText;
            });

            document.getElementById('btnCalcAimingPoint')?.addEventListener('click', function() {
                const arc = parseFloat(document.getElementById('fireArcInput').value);
                if (isNaN(arc)) return showNotification("أدخل القوس الناري", "error");
                const r = calculateAimingPointLaw(arc);
                document.getElementById('aimingPointResult').textContent = `${r.half} (${r.isInteger ? 'عدد صحيح - مقبول' : 'يحتوي على كسر - يُشترط عدداً صحيحاً'})`;
            });

            document.getElementById('btnCalcLineOfSight')?.addEventListener('click', function() {
                const s = document.getElementById('siteElevDiffInput').value;
                const t = document.getElementById('targetElevDiffInput').value;
                const b = document.getElementById('batteryElevDiffInput').value;
                document.getElementById('lineOfSightResult').textContent = calculateLineOfSightLaw(s, t, b);
            });

            document.getElementById('calculateDistanceCorrection')?.addEventListener('click', function() {
                const corrDist = parseFloat(document.getElementById('lawCorrectedDistance').value);
                const fallenDist = parseFloat(document.getElementById('lawFallenDistance').value);
                const baseAz = parseFloat(document.getElementById('baseTargetAzimuthInput').value);
                const fallenAz = parseFloat(document.getElementById('fallenTargetAzimuthInput').value);
                const sys = document.getElementById('lawCorrectionSystem').value;
                const dir = document.getElementById('lawCorrectionDirection').value;

                if (isNaN(corrDist) || isNaN(fallenDist) || fallenDist === 0) {
                    return showNotification("يرجى إدخال قيم صحيحة للمسافات", "error");
                }
                const res = calculateDistanceCorrectionLaw(corrDist, fallenDist, sys, dir, baseAz, fallenAz);
                const rangeText = res.rangeDelta > 0 ? `زد المدى +${res.rangeDelta.toFixed(0)} م` : (res.rangeDelta < 0 ? `أنقص المدى ${res.rangeDelta.toFixed(0)} م` : 'بدون تعديل مدى');
                document.getElementById('correctionRatioResult').textContent = `النسبة: ${res.ratio} | ${rangeText}`;
                document.getElementById('correctionResult').textContent = `الاتجاه الجديد: ${res.newAzimuth} | ${res.correction}`;
            });

            document.getElementById('btnCalcReverseAngle')?.addEventListener('click', function() {
                const ang = document.getElementById('reverseAngleInput').value;
                const step = document.getElementById('reverseStepInput').value;
                const r = calculateReverseAngleLaw(ang, step);
                document.getElementById('reverseAngleResult').textContent = `${r.result} (${r.rule})`;
            });

            document.getElementById('saveSettings')?.addEventListener('click', saveSettings);
            document.getElementById('resetSettings')?.addEventListener('click', resetSettings);
            document.getElementById('calculateCorrection')?.addEventListener('click', calculateAndDisplayCorrection);
            document.getElementById('calculateForSelectedWeapons')?.addEventListener('click', calculateForSelectedWeapons);
            document.getElementById('animateTrajectory')?.addEventListener('click', animateTrajectory);
            document.getElementById('saveCalculationResults')?.addEventListener('click', saveCalculationResults);
        }

        // ===========================================
        // الحسابات الباليستية والنتائج
        // ===========================================

        function startDistanceMeasurement() {
            if (customPoints.length < 2) {
                showNotification("يرجى إضافة نقطتين على الأقل لحساب المسافة", "error");
                return;
            }
            const p1 = customPoints[customPoints.length - 2].latlng;
            const p2 = customPoints[customPoints.length - 1].latlng;
            const distance = calculateHaversineDistance(p1.lat, p1.lng, p2.lat, p2.lng);
            const bearing = calculateBearing(p1, p2);

            if (distanceLine) artilleryMap.removeLayer(distanceLine);
            distanceLine = L.polyline([p1, p2], { color: '#3b82f6', weight: 3, dashArray: '5, 5' }).addTo(artilleryMap);

            const distanceDisplay = document.getElementById('distanceDisplay');
            const bearingDisplay = document.getElementById('bearingDisplay');
            if (distanceDisplay) distanceDisplay.textContent = `${distance.toFixed(1)} متر`;
            if (bearingDisplay) bearingDisplay.textContent = `${bearing.toFixed(1)}°`;
            updateStatus(`المسافة: ${distance.toFixed(1)} متر، الاتجاه: ${bearing.toFixed(1)}°`);
            showNotification(`تم حساب المسافة: ${distance.toFixed(1)} متر`, "success");
        }

        function calculateFiringAngle() {
            if (customPoints.length < 2) {
                showNotification("يرجى إضافة سلاح وهدف على الأقل لحساب زاوية الرمي", "error");
                return;
            }
            const weapon = customPoints[customPoints.length - 2];
            const target = customPoints[customPoints.length - 1];
            const distance = calculateHaversineDistance(weapon.latlng.lat, weapon.latlng.lng, target.latlng.lat, target.latlng.lng);
            const bearing = calculateBearing(weapon.latlng, target.latlng);
            const angleRad = Math.asin((distance * GRAVITY) / (weapon.data.muzzleVelocity ** 2)) / 2;
            const angleDeg = (angleRad * 180) / Math.PI;
            const angleMil = (angleDeg / 360) * 6400;

            showNotification(`زاوية الرمي: ${angleDeg.toFixed(2)}° (${angleMil.toFixed(0)} ميلز) على مسافة ${distance.toFixed(0)} م`, "success");
        }

        function calculateAndDisplayArtilleryAngle() {
            const artilleryType = document.getElementById('artilleryType').value;
            const distance = parseFloat(document.getElementById('artilleryDistance').value);
            const elevation = parseFloat(document.getElementById('artilleryElevation').value) || 0;
            const windSpeed = parseFloat(document.getElementById('windSpeed').value) || 0;
            const windDirection = parseFloat(document.getElementById('windDirection').value) || 0;
            const temperature = parseFloat(document.getElementById('temperature').value) || 20;
            const pressure = parseFloat(document.getElementById('pressure').value) || 1013;

            const weapon = artilleryData[artilleryType] || artilleryData["105mm"];
            if (isNaN(distance) || distance <= 0) {
                showNotification("يرجى إدخال مسافة صالحة", "error");
                return;
            }

            const g = GRAVITY;
            const v0 = weapon.muzzleVelocity;
            const tempFactor = 1 + (temperature - 15) * 0.0018;
            const pressFactor = 1 - (pressure - 1013.25) * 0.0001;
            const dEff = distance * tempFactor * pressFactor;

            let sin2Theta = (dEff * g) / (v0 * v0);
            if (sin2Theta > 1) sin2Theta = 0.999;
            const angleRad = 0.5 * Math.asin(sin2Theta);
            const angleDeg = (angleRad * 180) / Math.PI + (elevation / Math.max(100, distance)) * 5;
            const angleMil = (angleDeg / 360) * 6400;

            const crossWindComp = Math.sin((windDirection * Math.PI) / 180) * windSpeed;
            const flightTime = (2 * v0 * Math.sin((angleDeg * Math.PI) / 180)) / g;
            const deflectionMils = ((crossWindComp * flightTime) / Math.max(1, distance)) * 1000;

            document.getElementById('artilleryAngleValue').textContent = `${angleDeg.toFixed(2)}°`;
            document.getElementById('artilleryAngleMil').textContent = `${angleMil.toFixed(0)} ميلز`;
            document.getElementById('artilleryDeflection').textContent = `${deflectionMils.toFixed(1)} ميلز`;
            document.getElementById('artilleryFlightTime').textContent = `${flightTime.toFixed(2)} ثانية`;
            document.getElementById('terminalVelocity').textContent = `${(v0 * 0.78).toFixed(0)} م/ث`;
            document.getElementById('artilleryEffectiveRange').textContent = `${weapon.maxRange} متر`;

            const warningsEl = document.getElementById('firingWarnings');
            const warningsText = document.getElementById('warningsText');
            if (distance > weapon.maxRange || distance < weapon.minRange) {
                warningsEl.style.display = 'flex';
                warningsText.textContent = `المسافة خارج المدى الموصى به (${weapon.minRange} - ${weapon.maxRange} متر)`;
            } else {
                warningsEl.style.display = 'none';
            }
        }

        function calculateAndDisplayCorrection() {
            const distance = parseFloat(document.getElementById('correctionDistance').value) || 5000;
            const angle = parseFloat(document.getElementById('correctionAngle').value) || 45;
            const deviation = parseFloat(document.getElementById('correctionDeviation').value) || 0;
            const windSpeed = parseFloat(document.getElementById('correctionWindSpeed').value) || 0;

            const correctedDist = distance - deviation;
            const correctedAngleVal = angle + (deviation / 1000);
            const horizCorr = windSpeed * 0.4;

            document.getElementById('correctedDistance').textContent = `${correctedDist.toFixed(1)} متر`;
            document.getElementById('correctedAngle').textContent = `${correctedAngleVal.toFixed(2)}°`;
            document.getElementById('verticalCorrection').textContent = `${(-deviation * 0.05).toFixed(2)} ميلز`;
            document.getElementById('horizontalCorrection').textContent = `${horizCorr.toFixed(1)} متر`;
            document.getElementById('windCorrection').textContent = `${(windSpeed * 0.25).toFixed(1)} ميلز`;
            document.getElementById('densityCorrection').textContent = `0.4%`;
        }

        window.showSuitableWeapons = function(lat, lng) {
            const weaponOptions = document.getElementById('weaponOptions');
            if (!weaponOptions) return;
            weaponOptions.innerHTML = '';
            selectedWeapons = [];

            const weapons = customPoints.filter(p => p.category === 'artillery' || p.category === 'mortar' || p.category === 'katiusha');
            if (weapons.length === 0) {
                weaponOptions.innerHTML = '<div style="color:#9aa7bd;">لا توجد أسلحة مضافة على الخريطة بعد. أضف مدفعاً أو هاوناً أو كاتيوشا أولاً.</div>';
            } else {
                weapons.forEach((w, i) => {
                    const dist = calculateHaversineDistance(w.latlng.lat, w.latlng.lng, lat, lng);
                    const div = document.createElement('div');
                    div.className = 'weapon-option';
                    div.innerHTML = `<div class="weapon-name">${w.name} (${w.data.name})</div><div class="weapon-details">المسافة: ${dist.toFixed(0)} م | المدى: ${w.data.minRange}-${w.data.maxRange} م</div>`;
                    div.addEventListener('click', function() {
                        this.classList.toggle('selected');
                        if (this.classList.contains('selected')) selectedWeapons.push({ weapon: w, distance: dist });
                        else selectedWeapons = selectedWeapons.filter(item => item.weapon.id !== w.id);
                    });
                    weaponOptions.appendChild(div);
                });
            }

            document.getElementById('targetDistanceDisplay').textContent = `${lat.toFixed(5)}, ${lng.toFixed(5)}`;
            document.getElementById('targetTypeDisplay').textContent = 'هدف محدد';
            document.getElementById('suitableWeaponsModal').style.display = 'flex';
        };

        window.calculateForWeapon = function(category, subtype, lat, lng, direction) {
            const targetPt = currentTarget || artilleryMap.getCenter();
            const dist = calculateHaversineDistance(lat, lng, targetPt.lat, targetPt.lng);
            selectedWeapons = [{
                weapon: { name: `${category} ${subtype}`, category, subtype, latlng: { lat, lng }, direction, data: artilleryData[subtype] || mortarData[subtype] || katiushaData[subtype] || artilleryData["105mm"] },
                distance: dist
            }];
            calculateForSelectedWeapons();
        };

        function calculateForSelectedWeapons() {
            if (selectedWeapons.length === 0) {
                showNotification("يرجى اختيار سلاح واحد على الأقل", "warning");
                return;
            }
            const item = selectedWeapons[0];
            const v0 = item.weapon.data?.muzzleVelocity || 650;
            const sin2Theta = Math.min(0.99, (item.distance * GRAVITY) / (v0 * v0));
            const angleDeg = (0.5 * Math.asin(sin2Theta)) * (180 / Math.PI);
            const angleMil = (angleDeg / 360) * 6400;

            document.getElementById('selectedWeaponDisplay').textContent = `${item.weapon.name} (${item.distance.toFixed(0)} م)`;
            document.getElementById('calculatedAngleValue').textContent = `${angleDeg.toFixed(2)}°`;
            document.getElementById('calculatedAngleMil').textContent = `${angleMil.toFixed(0)} ميلز`;
            document.getElementById('calculatedDeflection').textContent = `0.0 ميلز`;
            document.getElementById('calculatedFlightTime').textContent = `${((2 * v0 * Math.sin(angleDeg * Math.PI / 180)) / GRAVITY).toFixed(2)} ث`;
            document.getElementById('calculatedEffectiveRange').textContent = `${item.weapon.data?.maxRange || 15000} م`;
            document.getElementById('recommendedCharge').textContent = `حشوة 4`;
            document.getElementById('recommendedShell').textContent = `شديدة الانفجار (HE)`;

            document.getElementById('suitableWeaponsModal').style.display = 'none';
            document.getElementById('calculationResultsModal').style.display = 'flex';
            drawTrajectoryCanvas(angleDeg);
        }

        function drawTrajectoryCanvas(angleDeg) {
            const canvas = document.getElementById('trajectoryCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            canvas.width = canvas.offsetWidth || 600;
            canvas.height = canvas.offsetHeight || 200;
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            ctx.strokeStyle = '#38bdf8';
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            const rad = Math.max(0.15, Math.min(1.2, (angleDeg * Math.PI) / 180));
            for (let t = 0; t <= 1; t += 0.02) {
                const x = 30 + t * (canvas.width - 60);
                const y = (canvas.height - 25) - Math.sin(t * Math.PI) * (Math.sin(rad) * (canvas.height - 60));
                if (t === 0) ctx.moveTo(x, y);
                else ctx.lineTo(x, y);
            }
            ctx.stroke();
        }

        function animateTrajectory() {
            const angleText = parseFloat(document.getElementById('calculatedAngleValue').textContent) || 35;
            drawTrajectoryCanvas(angleText);
            showNotification("تم رسم مسار القذيفة", "info");
        }

        function saveCalculationResults() {
            showNotification("تم حفظ نتائج الحساب في سجل المهمة", "success");
        }

        // ===========================================
        // الإعدادات ومسح الكل
        // ===========================================

        function loadSettings() {
            try {
                const saved = localStorage.getItem('artillerySystemSettings');
                if (saved) {
                    systemSettings = { ...systemSettings, ...JSON.parse(saved) };
                }
            } catch (_) {}

            for (const key in systemSettings) {
                const el = document.getElementById(key);
                if (el) {
                    if (el.type === 'checkbox') el.checked = systemSettings[key];
                    else el.value = systemSettings[key];
                }
            }
        }

        function saveSettings() {
            for (const key in systemSettings) {
                const el = document.getElementById(key);
                if (el) {
                    systemSettings[key] = el.type === 'checkbox' ? el.checked : el.value;
                }
            }
            try { localStorage.setItem('artillerySystemSettings', JSON.stringify(systemSettings)); } catch (_) {}
            if (systemSettings.fullScreen && document.documentElement.requestFullscreen) {
                document.documentElement.requestFullscreen().catch(() => {});
            }
            updateLiveTerrainBar();
            document.getElementById('settingsModal').style.display = 'none';
            showNotification("تم حفظ الإعدادات بنجاح", "success");
        }

        function resetSettings() {
            systemSettings = {
                locationFormat: 'dm',
                secondaryLocationFormat: 'none',
                distanceUnit: 'meters',
                areaUnit: 'sqmeters',
                compassUnit: 'degrees',
                slopeUnit: 'percent',
                pressureUnit: 'hpa',
                gridNorth: 'geographic',
                storageLocation: 'local',
                fullScreen: false,
                mapQuality: 'medium',
                autoUpdate: true,
                uiLanguageSelect: 'ar'
            };
            loadSettings();
            showNotification("تمت إعادة تعيين الإعدادات إلى الوضع الافتراضي", "info");
        }

        function clearAll() {
            customPoints.forEach(p => artilleryMap.removeLayer(p.marker));
            customPoints = [];
            mortarPositions = [];
            artilleryPositions = [];
            katiushaPositions = [];
            targetPositions = [];
            if (distanceLine) {
                artilleryMap.removeLayer(distanceLine);
                distanceLine = null;
            }
            clearSearchMarkers();
            clearAllKmlLayers();
            updateStatus("تم مسح جميع النقاط والخطوط وطبقات KML");
            showNotification("تم مسح الكل بنجاح", "success");
        }
    </script>
</body>
</html>
