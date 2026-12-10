frad-app/
├── .github/
│   └── workflows/
│       └── build-apk.yml          # بناء APK تلقائياً عند الرفع لـ GitHub
├── supabase/
│   └── schema.sql                 # جداول قاعدة البيانات + دوال الحماية + صلاحيات المدير
├── lib/
│   ├── main.dart                  # نقطة البداية، الثيم الداكن، وتوجيه RTL
│   ├── core/
│   │   ├── theme.dart             # ألوان FRAD (الخلفية الداكنة + الأخضر الفيروزي)
│   │   └── constants.dart         # مفاتيح الربط وقيم النقاط (500/يوم)
│   ├── models/
│   │   ├── user_profile.dart
│   │   ├── telecom_card.dart
│   │   └── order_model.dart
│   ├── services/
│   │   ├── auth_service.dart
│   │   ├── points_service.dart    # استدعاء دوال السيرفر لمنح النقاط
│   │   ├── store_service.dart     # الشراء الآمن من السيرفر
│   │   └── admin_service.dart     # إدارة الطلبات والمستخدمين وإرسال الأكواد
│   ├── screens/
│   │   ├── splash_screen.dart
│   │   ├── auth_screen.dart
│   │   ├── home_screen.dart
│   │   ├── earn_screen.dart       # الإعلانات + الدخول اليومي + الألعاب
│   │   ├── mini_game_screen.dart  # لعبة ترفيهية مدمجة (تخمين/ذاكرة)
│   │   ├── store_screen.dart      # بطاقات زين، آسياسيل، كورك (5$ و 10$)
│   │   ├── orders_screen.dart     # طلباتي + عرض كود التعبئة للمستخدم فقط
│   │   ├── notifications_screen.dart
│   │   ├── profile_screen.dart
│   │   └── admin_panel_screen.dart # لوحة الإدارة المحمية للمدير فقط
│   └── widgets/
│       └── card_item_widget.dart
├── pubspec.yaml
└── README.md
-- 1. جدول المستخدمين
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT NOT NULL,
  full_name TEXT,
  points INTEGER DEFAULT 0 CHECK (points >= 0),
  role TEXT DEFAULT  user  CHECK (role IN ( user ,  admin )),
  last_daily_login DATE,
  daily_ads_count INTEGER DEFAULT 0,
  daily_ads_date DATE,
  daily_game_claimed_date DATE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. جدول بطاقات الرصيد المتاحة في المتجر
CREATE TABLE public.cards (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  operator TEXT NOT NULL, --  زين العراق ,  آسياسيل ,  كورك 
  title TEXT NOT NULL,    --  بطاقة 5 دولار ,  بطاقة 10 دولار 
  value_usd INTEGER NOT NULL,
  points_cost INTEGER NOT NULL,
  is_active BOOLEAN DEFAULT TRUE
);

-- إدخال البطاقات الافتراضية
INSERT INTO public.cards (operator, title, value_usd, points_cost) VALUES
( زين العراق ,  بطاقة 5 دولار , 5, 10000),
( زين العراق ,  بطاقة 10 دولار , 10, 20000),
( آسياسيل ,  بطاقة 5 دولار , 5, 10000),
( آسياسيل ,  بطاقة 10 دولار , 10, 20000),
( كورك ,  بطاقة 5 دولار , 5, 10000),
( كورك ,  بطاقة 10 دولار , 10, 20000);

-- 3. جدول طلبات الشراء
CREATE TABLE public.orders (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) NOT NULL,
  card_id UUID REFERENCES public.cards(id) NOT NULL,
  points_spent INTEGER NOT NULL,
  status TEXT DEFAULT  قيد المراجعة  CHECK (status IN ( قيد المراجعة ,  قيد المعالجة ,  تم التسليم ,  مرفوض )),
  recharge_code TEXT, -- يظهر فقط لصاحب الطلب والمدير
  admin_note TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 4. جدول سجل النقاط
CREATE TABLE public.point_logs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) NOT NULL,
  amount INTEGER NOT NULL,
  source TEXT NOT NULL, --  تسجيل دخول يومي ,  مشاهدة إعلان ,  لعبة ترفيهية ,  شراء بطاقة ,  تعديل إداري 
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 5. جدول الإشعارات
CREATE TABLE public.notifications (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id), -- NULL يعني إشعار للمدير
  is_admin_notif BOOLEAN DEFAULT FALSE,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- ==========================================
-- دوال الخادم الآمنة (RPC) لمنع التلاعب
-- ==========================================

-- أ. دالة تسجيل الدخول اليومي (100 نقطة)
CREATE OR REPLACE FUNCTION claim_daily_login()
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_last_login DATE;
BEGIN
  SELECT last_daily_login INTO v_last_login FROM public.profiles WHERE id = v_user_id;
  IF v_last_login = CURRENT_DATE THEN
    RETURN jsonb_build_object( success , false,  message ,  لقد استلمت مكافأة تسجيل الدخول اليوم بالفعل );
  END IF;

  UPDATE public.profiles SET points = points + 100, last_daily_login = CURRENT_DATE WHERE id = v_user_id;
  INSERT INTO public.point_logs (user_id, amount, source) VALUES (v_user_id, 100,  تسجيل دخول يومي );
  RETURN jsonb_build_object( success , true,  message ,  تمت إضافة 100 نقطة بنجاح );
END;
$$;

-- ب. دالة مكافأة الإعلان (60 نقطة × 5 مرات = 300 نقطة)
CREATE OR REPLACE FUNCTION claim_ad_reward()
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_count INTEGER;
  v_date DATE;
BEGIN
  SELECT daily_ads_count, daily_ads_date INTO v_count, v_date FROM public.profiles WHERE id = v_user_id;
  IF v_date IS DISTINCT FROM CURRENT_DATE THEN
    v_count := 0;
  END IF;

  IF v_count >= 5 THEN
    RETURN jsonb_build_object( success , false,  message ,  وصلت للحد الأقصى لمشاهدة الإعلانات اليوم (5 إعلانات) );
  END IF;

  UPDATE public.profiles 
  SET points = points + 60, daily_ads_count = v_count + 1, daily_ads_date = CURRENT_DATE 
  WHERE id = v_user_id;
  
  INSERT INTO public.point_logs (user_id, amount, source) VALUES (v_user_id, 60,  مشاهدة إعلان مكتمل );
  RETURN jsonb_build_object( success , true,  message ,  تمت إضافة 60 نقطة );
END;
$$;

-- ج. دالة شراء بطاقة رصيد (خصم آمن + إشعار للإدارة والمستخدم)
CREATE OR REPLACE FUNCTION purchase_card(p_card_id UUID)
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_user_points INTEGER;
  v_user_email TEXT;
  v_card RECORD;
  v_order_id UUID;
BEGIN
  SELECT points, email INTO v_user_points, v_user_email FROM public.profiles WHERE id = v_user_id;
  SELECT * INTO v_card FROM public.cards WHERE id = p_card_id AND is_active = TRUE;

  IF NOT FOUND THEN
    RETURN jsonb_build_object( success , false,  message ,  البطاقة غير متوفرة );
  END IF;

  IF v_user_points < v_card.points_cost THEN
    RETURN jsonb_build_object( success , false,  message ,  نقاطك غير كافية لإتمام عملية الشراء );
  END IF;

  -- خصم النقاط
  UPDATE public.profiles SET points = points - v_card.points_cost WHERE id = v_user_id;
  INSERT INTO public.point_logs (user_id, amount, source) VALUES (v_user_id, -v_card.points_cost,  شراء   || v_card.operator ||   -   || v_card.title);

  -- إنشاء الطلب
  INSERT INTO public.orders (user_id, card_id, points_spent, status)
  VALUES (v_user_id, p_card_id, v_card.points_cost,  قيد المراجعة ) RETURNING id INTO v_order_id;

  -- إشعار للمستخدم
  INSERT INTO public.notifications (user_id, title, body)
  VALUES (v_user_id,  تم إنشاء طلبك ,  طلبك لشراء   || v_card.operator ||   (  || v_card.title ||  ) قيد المراجعة. );

  -- إشعار لصاحب التطبيق (المدير)
  INSERT INTO public.notifications (is_admin_notif, title, body)
  VALUES (TRUE,  طلب شراء جديد #  || LEFT(v_order_id::TEXT, 8), 
           المستخدم:   || v_user_email ||   | البطاقة:   || v_card.operator ||     || v_card.title ||   | النقاط:   || v_card.points_cost);

  RETURN jsonb_build_object( success , true,  message ,  طلبك قيد المراجعة );
END;
$$;

-- د. سياسات الأمان (Row Level Security)
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.point_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.notifications ENABLE ROW LEVEL SECURITY;

-- المستخدم يرى بياناته فقط، والمدير يرى الكل
CREATE POLICY "Users view own profile or admin all" ON public.profiles
  FOR SELECT USING (auth.uid() = id OR EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role =  admin ));

CREATE POLICY "Users view own orders or admin all" ON public.orders
  FOR SELECT USING (auth.uid() = user_id OR EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role =  admin ));

CREATE POLICY "Admin updates orders" ON public.orders
  FOR UPDATE USING (EXISTS (SELECT 1 FROM public.profiles WHERE id = auth.uid() AND role =  admin ));
name: frad_app
description: تطبيق FRAD لجمع النقاط واستبدالها برصيد الهاتف
version: 1.0.0+1

environment:
  sdk:  >=3.2.0 <4.0.0 

dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter
  supabase_flutter: ^2.5.0
  google_mobile_ads: ^5.1.0
  google_fonts: ^6.2.1
  intl: ^0.19.0

flutter:
  uses-material-design: true
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

class FradTheme {
  static const Color darkBg = Color(0xFF0B1315);
  static const Color cardBg = Color(0xFF132024);
  static const Color turquoise = Color(0xFF00D1B2); // الأخضر الفيروزي
  static const Color textPrimary = Color(0xFFF0F4F5);
  static const Color textSecondary = Color(0xFF94A3B8);

  static ThemeData get darkTheme {
    return ThemeData(
      brightness: Brightness.dark,
      scaffoldBackgroundColor: darkBg,
      primaryColor: turquoise,
      colorScheme: const ColorScheme.dark(
        primary: turquoise,
        secondary: turquoise,
        surface: cardBg,
      ),
      textTheme: GoogleFonts.cairoTextTheme(ThemeData.dark().textTheme).apply(
        bodyColor: textPrimary,
        displayColor: textPrimary,
      ),
      appBarTheme: const AppBarTheme(
        backgroundColor: darkBg,
        elevation: 0,
        centerTitle: true,
        foregroundColor: turquoise,
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          backgroundColor: turquoise,
          foregroundColor: darkBg,
          textStyle: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
          padding: const EdgeInsets.symmetric(vertical: 14, horizontal: 24),
        ),
      ),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'package:supabase_flutter/supabase_flutter.dart';
import 'package:google_mobile_ads/google_mobile_ads.dart';
import 'core/theme.dart';
import 'screens/splash_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await MobileAds.instance.initialize();
  
  await Supabase.initialize(
    url: 'YOUR_SUPABASE_URL',
    anonKey: 'YOUR_SUPABASE_ANON_KEY',
  );

  runApp(const FradApp());
}

class FradApp extends StatelessWidget {
  const FradApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'FRAD',
      debugShowCheckedModeBanner: false,
      theme: FradTheme.darkTheme,
      locale: const Locale('ar', 'IQ'),
      supportedLocales: const [Locale('ar', 'IQ')],
      localizationsDelegates: const [
        GlobalMaterialLocalizations.delegate,
        GlobalWidgetsLocalizations.delegate,
        GlobalCupertinoLocalizations.delegate,
      ],
      home: const SplashScreen(),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';
import '../core/theme.dart';

class StoreScreen extends StatefulWidget {
  const StoreScreen({super.key});

  @override
  State<StoreScreen> createState() => _StoreScreenState();
}

class _StoreScreenState extends State<StoreScreen> {
  final _supabase = Supabase.instance.client;
  bool _isLoading = false;

  Future<void> _confirmAndBuy(Map<String, dynamic> card) async {
    final confirmed = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        backgroundColor: FradTheme.cardBg,
        title: const Text('تأكيد شراء البطاقة'),
        content: Text(
          'هل تريد شراء ${card['operator']} (${card['title']}) مقابل ${card['points_cost']} نقطة؟',
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('إلغاء')),
          ElevatedButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('تأكيد الشراء')),
        ],
      ),
    );

    if (confirmed != true) return;

    setState(() => _isLoading = true);
    try {
      final res = await _supabase.rpc('purchase_card', params: {'p_card_id': card['id']});
      if (!mounted) return;
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text(res['message']),
          backgroundColor: res['success'] ? FradTheme.turquoise : Colors.redAccent,
        ),
      );
    } finally {
      if (mounted) setState(() => _isLoading = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('متجر بطاقات الرصيد')),
      body: FutureBuilder(
        future: _supabase.from('cards').select().eq('is_active', true).order('value_usd'),
        builder: (context, snapshot) {
          if (!snapshot.hasData) {
            return const Center(child: CircularProgressIndicator(color: FradTheme.turquoise));
          }
          final cards = snapshot.data as List<dynamic>;
          return Stack(
            children: [
              GridView.builder(
                padding: const EdgeInsets.all(16),
                gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                  crossAxisCount: 2,
                  childAspectRatio: 0.85,
                  crossAxisSpacing: 12,
                  mainAxisSpacing: 12,
                ),
                itemCount: cards.length,
                itemBuilder: (context, index) {
                  final card = cards[index];
                  return Container(
                    padding: const EdgeInsets.all(14),
                    decoration: BoxDecoration(
                      color: FradTheme.cardBg,
                      borderRadius: BorderRadius.circular(16),
                      border: Border.all(color: FradTheme.turquoise.withOpacity(0.3)),
                    ),
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      children: [
                        Text(
                          card['operator'],
                          style: const TextStyle(
                            color: FradTheme.turquoise,
                            fontWeight: FontWeight.bold,
                            fontSize: 18,
                          ),
                        ),
                        Text(card['title'], style: const TextStyle(fontSize: 16)),
                        Text(
                          '${card['points_cost']} نقطة',
                          style: const TextStyle(color: FradTheme.textSecondary, fontWeight: FontWeight.w600),
                        ),
                        SizedBox(
                          width: double.infinity,
                          child: ElevatedButton(
                            onPressed: _isLoading ? null : () => _confirmAndBuy(card),
                            child: const Text('شراء'),
                          ),
                        ),
                      ],
                    ),
                  );
                },
              ),
              if (_isLoading)
                Container(
                  color: Colors.black54,
                  child: const Center(child: CircularProgressIndicator(color: FradTheme.turquoise)),
                ),
            ],
          );
        },
      ),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';
import '../core/theme.dart';

class AdminPanelScreen extends StatefulWidget {
  const AdminPanelScreen({super.key});

  @override
  State<AdminPanelScreen> createState() => _AdminPanelScreenState();
}

class _AdminPanelScreenState extends State<AdminPanelScreen> {
  final _supabase = Supabase.instance.client;

  Future<void> _deliverOrder(Map<String, dynamic> order) async {
    final codeController = TextEditingController();
    final sent = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        backgroundColor: FradTheme.cardBg,
        title: const Text('إرسال كود التعبئة'),
        content: TextField(
          controller: codeController,
          decoration: const InputDecoration(
            labelText: 'أدخل كود بطاقة الرصيد هنا',
            border: OutlineInputBorder(),
          ),
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('إلغاء')),
          ElevatedButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('تسليم وإرسال')),
        ],
      ),
    );

    if (sent == true && codeController.text.trim().isNotEmpty) {
      await _supabase.from('orders').update({
        'status': 'تم التسليم',
        'recharge_code': codeController.text.trim(),
      }).eq('id', order['id']);

      await _supabase.from('notifications').insert({
        'user_id': order['user_id'],
        'title': 'تم تسليم الرصيد بنجاح',
        'body': 'تم إرسال كود التعبئة الخاص بطلبك. افتح صفحة طلباتي لنسخ الكود.',
      });
      setState(() {});
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('لوحة إدارة FRAD')),
      body: FutureBuilder(
        future: _supabase
            .from('orders')
            .select('*, profiles(email, full_name), cards(operator, title)')
            .order('created_at', ascending: false),
        builder: (context, snapshot) {
          if (!snapshot.hasData) {
            return const Center(child: CircularProgressIndicator(color: FradTheme.turquoise));
          }
          final orders = snapshot.data as List<dynamic>;
          return ListView.builder(
            padding: const EdgeInsets.all(16),
            itemCount: orders.length,
            itemBuilder: (context, index) {
              final order = orders[index];
              final user = order['profiles'];
              final card = order['cards'];
              return Card(
                color: FradTheme.cardBg,
                margin: const EdgeInsets.only(bottom: 12),
                child: Padding(
                  padding: const EdgeInsets.all(14),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Text('المستخدم: ${user['email']}', style: const TextStyle(fontWeight: FontWeight.bold)),
                      Text('البطاقة: ${card['operator']} - ${card['title']} (${order['points_spent']} نقطة)'),
                      Text('الحالة: ${order['status']}', style: const TextStyle(color: FradTheme.turquoise)),
                      const SizedBox(height: 10),
                      if (order['status'] != 'تم التسليم')
                        Row(
                          children: [
                            ElevatedButton(
                              onPressed: () => _deliverOrder(order),
                              child: const Text('إرسال الكود وتسليم'),
                            ),
                            const SizedBox(width: 10),
                            OutlinedButton(
                              onPressed: () async {
                                await _supabase.from('orders').update({'status': 'مرفوض'}).eq('id', order['id']);
                                setState(() {});
                              },
                              child: const Text('رفض الطلب', style: TextStyle(color: Colors.redAccent)),
                            ),
                          ],
                        ),
                    ],
                  ),
                ),
              );
            },
          );
        },
      ),
    );
  }
}
name: Build FRAD Android APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'zulu'
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'
      - run: flutter pub get
      - run: flutter build apk --release
      - name: Upload FRAD APK
        uses: actions/upload-artifact@v4
        with:
          name: FRAD-Release-APK
          path: build/app/outputs/flutter-apk/app-release.apk
git init
git add .
git commit -m "Initial release of FRAD Android App"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/frad-app.git
git push -u origin main
