# nova-ai
import 'package:flutter/material.dart';

void main() {
  runApp(const NovaAI());
}

class NovaAI extends StatelessWidget {
  const NovaAI({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'NOVA AI',
      theme: ThemeData(
        brightness: Brightness.dark,
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF8B5CF6),
          brightness: Brightness.dark,
        ),
        scaffoldBackgroundColor: const Color(0xFF090D18),
        useMaterial3: true,
      ),
      home: const NovaHome(),
    );
  }
}

class NovaHome extends StatefulWidget {
  const NovaHome({super.key});

  @override
  State<NovaHome> createState() => _NovaHomeState();
}

class _NovaHomeState extends State<NovaHome> {
  int selected = 0;

  final pages = const [
    Dashboard(),
    ChatScreen(),
    ToolsScreen(),
  ];

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        final wide = constraints.maxWidth >= 700;

        return Scaffold(
          body: Row(
            children: [
              if (wide)
                NavigationRail(
                  selectedIndex: selected,
                  onDestinationSelected: (value) {
                    setState(() => selected = value);
                  },
                  labelType: NavigationRailLabelType.all,
                  leading: const Padding(
                    padding: EdgeInsets.symmetric(vertical: 24),
                    child: Icon(
                      Icons.auto_awesome,
                      size: 34,
                      color: Color(0xFFA78BFA),
                    ),
                  ),
                  destinations: const [
                    NavigationRailDestination(
                      icon: Icon(Icons.home_outlined),
                      label: Text('خانه'),
                    ),
                    NavigationRailDestination(
                      icon: Icon(Icons.chat_outlined),
                      label: Text('گفت‌وگو'),
                    ),
                    NavigationRailDestination(
                      icon: Icon(Icons.grid_view),
                      label: Text('ابزارها'),
                    ),
                  ],
                ),
              Expanded(child: pages[selected]),
            ],
          ),
          bottomNavigationBar: wide
              ? null
              : NavigationBar(
                  selectedIndex: selected,
                  onDestinationSelected: (value) {
                    setState(() => selected = value);
                  },
                  destinations: const [
                    NavigationDestination(
                      icon: Icon(Icons.home_outlined),
                      label: 'خانه',
                    ),
                    NavigationDestination(
                      icon: Icon(Icons.chat_outlined),
                      label: 'چت',
                    ),
                    NavigationDestination(
                      icon: Icon(Icons.grid_view),
                      label: 'ابزارها',
                    ),
                  ],
                ),
        );
      },
    );
  }
}

class Dashboard extends StatelessWidget {
  const Dashboard({super.key});

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: ListView(
        padding: const EdgeInsets.all(22),
        children: [
          const Text(
            'NOVA AI',
            style: TextStyle(
              fontSize: 30,
              fontWeight: FontWeight.bold,
              letterSpacing: 2,
            ),
          ),
          const SizedBox(height: 8),
          const Text(
            'دنیای هوش مصنوعی در یک اپلیکیشن',
            style: TextStyle(color: Colors.white60),
          ),
          const SizedBox(height: 28),
          Container(
            padding: const EdgeInsets.all(22),
            decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(22),
              gradient: const LinearGradient(
                colors: [
                  Color(0xFF4338CA),
                  Color(0xFF7C3AED),
                  Color(0xFF312E81),
                ],
              ),
            ),
            child: const Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Icon(Icons.auto_awesome, size: 35),
                SizedBox(height: 15),
                Text(
                  'سلام! من NOVA هستم.',
                  style: TextStyle(
                    fontSize: 23,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(height: 8),
                Text('چه چیزی می‌خواهی خلق کنیم؟'),
              ],
            ),
          ),
          const SizedBox(height: 28),
          const Text(
            'ابزارهای هوشمند',
            style: TextStyle(
              fontSize: 20,
              fontWeight: FontWeight.bold,
            ),
          ),
          const SizedBox(height: 16),
          LayoutBuilder(
            builder: (context, constraints) {
              final count = constraints.maxWidth > 650 ? 3 : 2;

              return GridView.count(
                crossAxisCount: count,
                shrinkWrap: true,
                physics: const NeverScrollableScrollPhysics(),
                mainAxisSpacing: 12,
                crossAxisSpacing: 12,
                childAspectRatio: 1.15,
                children: const [
                  ToolCard(
                    title: 'NOVA Chat',
                    subtitle: 'گفت‌وگوی هوشمند',
                    icon: Icons.chat_bubble_outline,
                  ),
                  ToolCard(
                    title: 'NOVA Image',
                    subtitle: 'ساخت تصویر',
                    icon: Icons.image_outlined,
                  ),
                  ToolCard(
                    title: 'NOVA Video',
                    subtitle: 'ساخت ویدئو',
                    icon: Icons.video_library_outlined,
                  ),
                  ToolCard(
                    title: 'NOVA Voice',
                    subtitle: 'ابزارهای صوتی',
                    icon: Icons.mic_none,
                  ),
                  ToolCard(
                    title: 'NOVA Code',
                    subtitle: 'برنامه‌نویسی',
                    icon: Icons.code,
                  ),
                  ToolCard(
                    title: 'Documents',
                    subtitle: 'تحلیل فایل',
                    icon: Icons.description_outlined,
                  ),
                ],
              );
            },
          ),
        ],
      ),
    );
  }
}

class ToolCard extends StatelessWidget {
  final String title;
  final String subtitle;
  final IconData icon;

  const ToolCard({
    super.key,
    required this.title,
    required this.subtitle,
    required this.icon,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(14),
      decoration: BoxDecoration(
        color: const Color(0xFF151C2C),
        borderRadius: BorderRadius.circular(18),
        border: Border.all(color: Colors.white12),
      ),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(icon, size: 30, color: const Color(0xFFA78BFA)),
          const SizedBox(height: 10),
          Text(
            title,
            style: const TextStyle(fontWeight: FontWeight.bold),
          ),
          const SizedBox(height: 5),
          Text(
            subtitle,
            textAlign: TextAlign.center,
            style: const TextStyle(
              color: Colors.white54,
              fontSize: 12,
            ),
          ),
        ],
      ),
    );
  }
}

class ChatScreen extends StatefulWidget {
  const ChatScreen({super.key});

  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  final controller = TextEditingController();

  final messages = <Map<String, String>>[
    {
      'role': 'nova',
      'text': 'سلام! من NOVA AI هستم. چطور می‌توانم کمکت کنم؟'
    }
  ];

  void sendMessage() {
    final text = controller.text.trim();
    if (text.isEmpty) return;

    setState(() {
      messages.add({'role': 'user', 'text': text});
      messages.add({
        'role': 'nova',
        'text': 'پیام تو دریافت شد! اتصال هوش مصنوعی در مرحله بعد فعال می‌شود.'
      });
      controller.clear();
    });
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Column(
        children: [
          const Padding(
            padding: EdgeInsets.all(18),
            child: Row(
              children: [
                Icon(Icons.auto_awesome, color: Color(0xFFA78BFA)),
                SizedBox(width: 10),
                Text(
                  'NOVA Chat',
                  style: TextStyle(
                    fontSize: 21,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              padding: const EdgeInsets.all(16),
              itemCount: messages.length,
              itemBuilder: (context, index) {
                final message = messages[index];
                final isUser = message['role'] == 'user';

                return Align(
                  alignment: isUser
                      ? Alignment.centerRight
                      : Alignment.centerLeft,
                  child: Container(
                    constraints: const BoxConstraints(maxWidth: 550),
                    margin: const EdgeInsets.only(bottom: 12),
                    padding: const EdgeInsets.all(15),
                    decoration: BoxDecoration(
                      color: isUser
                          ? const Color(0xFF4F46E5)
                          : const Color(0xFF1A2233),
                      borderRadius: BorderRadius.circular(16),
                    ),
                    child: Text(message['text'] ?? ''),
                  ),
                );
              },
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(14),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: controller,
                    onSubmitted: (_) => sendMessage(),
                    decoration: InputDecoration(
                      hintText: 'پیامت را بنویس...',
                      filled: true,
                      fillColor: const Color(0xFF1A2233),
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(18),
                        borderSide: BorderSide.none,
                      ),
                    ),
                  ),
                ),
                const SizedBox(width: 8),
                IconButton.filled(
                  onPressed: sendMessage,
                  icon: const Icon(Icons.send),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class ToolsScreen extends StatelessWidget {
  const ToolsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return const Dashboard();
  }
}
