# MiniProject-
Decentralised Offline Communication and Response Network using Flutter, Bluetooth, Wi-Fi and multi-hop mesh communication.
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'dart:typed_data';

import 'package:flutter/material.dart';
import 'package:speech_to_text/speech_to_text.dart' as stt;
import 'package:flutter/services.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:geolocator/geolocator.dart';
import 'package:url_launcher/url_launcher.dart';
import 'package:nearby_connections/nearby_connections.dart';
import 'package:permission_handler/permission_handler.dart';
import 'package:flutter_map/flutter_map.dart';
import 'package:latlong2/latlong.dart';
import 'package:path_provider/path_provider.dart';
import 'package:flutter_contacts/flutter_contacts.dart' as fc;
import 'package:record/record.dart';
import 'package:just_audio/just_audio.dart';
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:flutter_phone_direct_caller/flutter_phone_direct_caller.dart';

// LOCK SCREEN ONE-TAP SOS

final FlutterLocalNotificationsPlugin _notifPlugin =
    FlutterLocalNotificationsPlugin();

Future<void> initLockScreenSos() async {
  const AndroidInitializationSettings androidSettings =
      AndroidInitializationSettings('@mipmap/ic_launcher');

  await _notifPlugin.initialize(
    const InitializationSettings(android: androidSettings),
    onDidReceiveNotificationResponse: (response) async {
      await lockScreenSosTrigger();
    },
  );

  await _showLockScreenNotification();
}

Future<void> _showLockScreenNotification() async {
  await _notifPlugin.show(
    99,
    '🆘 DisasterMesh — Tap for instant SOS',
    'Sends SMS + calls contacts automatically. No internet needed.',
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'sos_lock_channel',
        'SOS Lock Screen',
        channelDescription: 'One-tap emergency SOS from lock screen',
        importance: Importance.max,
        priority: Priority.max,
        ongoing: true,
        visibility: NotificationVisibility.public,
        showWhen: false,
        color: Color(0xFFE53935),
        enableLights: true,
        ledColor: Color(0xFFE53935),
        ledOnMs: 300,
        ledOffMs: 300,
      ),
    ),
  );
}

bool _lockScreenSosRunning = false;

Future<void> lockScreenSosTrigger() async {
  if (_lockScreenSosRunning) return;

  _lockScreenSosRunning = true;

  try {
    final prefs = await SharedPreferences.getInstance();

    final name =
        (prefs.getString('profile_name') ?? '').trim();

    final phone1 =
        (prefs.getString('profile_phone') ?? '').trim();

    final phone2 =
        (prefs.getString('profile_emergency_contact_2') ?? '').trim();

    final phone3 =
        (prefs.getString('profile_emergency_contact_3') ?? '').trim();

    if (name.isEmpty || phone1.isEmpty) return;

    final contacts = [phone1, phone2, phone3]
        .where((c) => c.isNotEmpty)
        .toList();

    // Capture GPS location

    String mapLink = 'Location unavailable';

    try {
      Position? pos =
          await Geolocator.getLastKnownPosition();

      pos ??= await Geolocator.getCurrentPosition(
        locationSettings: const LocationSettings(
          accuracy: LocationAccuracy.medium,
          timeLimit: Duration(seconds: 5),
        ),
      );

      mapLink =
          'https://maps.google.com/?q=${pos.latitude},${pos.longitude}';

    } catch (_) {}

    final now = DateTime.now();

    final timeStr =
        '${now.day}/${now.month}/${now.year} '
        '${now.hour}:${now.minute.toString().padLeft(2, '0')}';

    final message =
        '🆘 EMERGENCY SOS\n'
        'Name: $name\n'
        'Location: $mapLink\n'
        'Time: $timeStr\n'
        'Please call back or send help immediately!\n'
        'Sent via DisasterMesh';

    for (final contact in contacts) {
      try {
        await launchUrl(
          Uri(
            scheme: 'sms',
            path: contact,
            queryParameters: {'body': message},
          ),
          mode: LaunchMode.externalApplication,
        );
      } catch (_) {}
    }

    await Future.delayed(const Duration(seconds: 2));

    await _callSequence(contacts);

  } finally {
    _lockScreenSosRunning = false;
  }
}

Future<void> _callSequence(List<String> contacts) async {
  while (true) {
    for (final contact in contacts) {
      await FlutterPhoneDirectCaller.callNumber(contact);

      await Future.delayed(
        const Duration(seconds: 20),
      );
    }

    await Future.delayed(
      const Duration(seconds: 30),
    );
  }
}

// MAIN APPLICATION

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await [
    Permission.phone,
    Permission.sms,
    Permission.notification,
    Permission.location,
  ].request();

  await initLockScreenSos();

  runApp(const DisasterMeshApp());
}

// NATIVE ANDROID COMMUNICATION

const MethodChannel _emergencyAlertChannel =
    MethodChannel(
      'com.example.disaster_mesh/emergency_alert',
    );

final GlobalKey<NavigatorState> _disasterMeshNavigatorKey =
    GlobalKey<NavigatorState>();

bool _meshAppIsForeground = true;

Future<void> startPersistentSosAlert({
  required String alertId,
  required String sender,
  required String message,
}) async {
  try {
    await _emergencyAlertChannel.invokeMethod<void>(
      'startEmergencyAlert',
      {
        'alertId': alertId,
        'sender': sender,
        'message': message,
      },
    );
  } on PlatformException catch (e) {
    debugPrint(
      'Could not start persistent SOS alert: ${e.message}',
    );
  } on MissingPluginException catch (e) {
    debugPrint(
      'SOS alert native bridge is unavailable: $e',
    );
  }
}

Future<void> stopPersistentSosAlert() async {
  try {
    await _emergencyAlertChannel.invokeMethod<void>(
      'stopEmergencyAlert',
    );
  } on PlatformException catch (e) {
    debugPrint(
      'Could not stop persistent SOS alert: ${e.message}',
    );
  } on MissingPluginException catch (_) {}
}

// MESH NETWORK DATA STRUCTURES

final Map<String, String> meshConnectedDevices = {};

final Set<String> meshSeenSosIds = {};

final Map<String, Set<String>> meshSosAcknowledgedBy = {};

final Map<String, String> meshSosPreviousHop = {};

final Set<String> meshSeenSosAckIds = {};

final Set<String> meshSosAckSentIds = {};

final List<Map<String, dynamic>> meshMapSosAlerts = [];

void saveMapSosAlert(Map<String, dynamic> alert) {
  final id = alert['id']?.toString() ?? '';

  if (id.isEmpty) return;

  meshMapSosAlerts.removeWhere(
    (item) => item['id']?.toString() == id,
  );

  meshMapSosAlerts.insert(
    0,
    Map<String, dynamic>.from(alert),
  );
}
