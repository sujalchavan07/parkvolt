/**
 * ParkVolt — Pune EV Parking & Charging Platform (Single-File Standalone Build)
 *
 * Generated from the modular `src/` codebase so this single file can be run
 * directly in standalone TSX sandboxes OR via the modular Vite app (`src/App.tsx`).
 *
 * DEMO BOUNDARIES (important for security / code-quality review):
 * - Auth, OTP, role elevation, and RBAC are client-side only. Production must
 *   enforce JWT/session auth and server-side authorization on every mutation.
 * - computeChainHash is a deterministic demo checksum, NOT cryptographic SHA-256.
 *   Production audit chain must use Web Crypto or server HMAC-SHA256.
 * - QR "hmac_sha256_*" tokens are simulated random hex for UI demo only.
 * - File validation (size / extension / name sanitization / magic bytes) runs in
 *   the browser; the same checks must be mirrored on the upload API.
 * - No real payment / Razorpay / OCPP backend is connected.
 */
import React, { useCallback, useEffect, useMemo, useRef, useState } from "react";
import {
  AlertTriangle,
  ArrowLeft,
  ArrowRight,
  BatteryCharging,
  Bell,
  Building2,
  Calendar,
  Camera,
  Car,
  CheckCircle2,
  ChevronDown,
  Clock,
  CreditCard,
  Download,
  Eye,
  EyeOff,
  FileText,
  HelpCircle,
  Info,
  Landmark,
  LayoutDashboard,
  Lock,
  LogOut,
  MapPin,
  Menu,
  Navigation,
  Plus,
  QrCode,
  RefreshCw,
  Search,
  Settings,
  ShieldAlert,
  ShieldCheck,
  Smartphone,
  Sparkles,
  Star,
  Sun,
  Upload,
  UserCheck,
  Wallet,
  X,
  Zap,
} from "lucide-react";


// --- src/types/parkvolt.ts ---

type UserRole = "CUSTOMER" | "HOST" | "ADMIN";

interface User {
  id: string;
  name: string;
  email: string;
  role: UserRole;
}

type ConnectorType = "TYPE2" | "CCS2" | "BHARAT_AC001" | "CHADEMO";

interface EvSpec {
  id: string;
  make: string;
  model: string;
  batteryKwh: number;
  connectors: ConnectorType[];
  maxAcKw: number;
  maxDcKw: number;
}

interface Vehicle extends EvSpec {
  garageId: string;
  plate: string;
  isDefault: boolean;
}

interface PropertySlot {
  id: string;
  code: string;
  type: "EV_BAY" | "STANDARD";
  status: "AVAILABLE" | "OCCUPIED" | "RESERVED";
}

interface PropertyReview {
  user: string;
  rating: number;
  date: string;
  text: string;
}

type HostType = "HOTEL" | "OFFICE" | "MALL" | "COMMERCIAL" | "HOSPITAL";

interface Property {
  id: string;
  name: string;
  hostType: HostType;
  locality: string;
  address: string;
  distanceKm: number;
  rating: number;
  reviewCount: number;
  chargeConfidence: number;
  baseHourlyRate: number;
  ratePerKwh: number;
  hasParking: boolean;
  hasCharging: boolean;
  connectors: ConnectorType[];
  powerKw: number;
  covered: boolean;
  security24x7: boolean;
  stayBundlePreview: boolean;
  solarWindow: string;
  complementaryWindow: string;
  status: "APPROVED" | "PENDING_VERIFICATION" | "REJECTED";
  mapX: number;
  mapY: number;
  slots: PropertySlot[];
  image: string;
  gallery: string[];
  reviews: PropertyReview[];
}

interface PendingVerification {
  id: string;
  propertyName: string;
  hostName: string;
  hostType: HostType;
  locality: string;
  address: string;
  baseHourlyRate: number;
  ratePerKwh: number;
  connectors: ConnectorType[];
  powerKw: number;
  covered: boolean;
  aiFlags: string[];
  aiScore: number;
  submittedAt: string;
  status: "PENDING_VERIFICATION" | "APPROVED" | "REJECTED";
  image: string;
}

type BookingMode = "PARK_CHARGE" | "PARK_ONLY";
type BookingStatus = "CONFIRMED" | "CHECKED_IN" | "CHARGING" | "COMPLETED" | "CANCELLED";
type PaymentMethod = "UPI" | "CARD" | "NETBANK" | "WALLET";

interface Booking {
  id: string;
  ref: string;
  propertyId: string;
  propertyName: string;
  locality: string;
  slotCode: string;
  date: string;
  startTime: string;
  endTime: string;
  durationHrs: number;
  mode: BookingMode;
  connector: string;
  vehicleLabel: string;
  parkingFee: number;
  chargingEst: number;
  platformFee: number;
  convenienceFee: number;
  gst: number;
  totalAmount: number;
  status: BookingStatus;
  qrSignature: string;
  qrUsedAt: string | null;
  image: string;
}

interface AuditEntry {
  seq: number;
  actor: string;
  action: string;
  entityId: string;
  timestamp: string;
  details: string;
  prevHash: string;
  entryHash: string;
}

type SocietyVerificationStatus =
  | "NOT_STARTED"
  | "DRAFT"
  | "PENDING_REVIEW"
  | "VERIFIED"
  | "ACTION_REQUIRED"
  | "REJECTED";

type OwnerRelationship = "SELF" | "FAMILY" | "COMPANY_LEASE" | "OTHER";
type GovtIdType =
  | "DRIVING_LICENCE"
  | "PASSPORT"
  | "VOTER_ID"
  | "PAN"
  | "MASKED_AADHAAR";

interface SocietySubmission {
  id: string;
  applicantName: string;
  mobile: string;
  idType: GovtIdType;
  idLast4: string;
  regNumber: string;
  makeAndModel: string;
  vehicleColor: string;
  rcOwnerName: string;
  ownerRelationship: OwnerRelationship;
  submittedAt: string;
  status: "PENDING_REVIEW" | "VERIFIED" | "ACTION_REQUIRED" | "REJECTED";
  apiMatchScore: number;
  isCurrentUser: boolean;
}

interface SocietyFormState {
  fullLegalName: string;
  mobileNumber: string;
  otpSent: boolean;
  otpInput: string;
  otpVerified: boolean;
  email: string;
  idType: GovtIdType;
  idNumber: string;
  idFrontFile: string;
  idBackFile: string;
  sameAsIdAddress: boolean;
  addressLine: string;
  pincode: string;
  addressProofFile: string;
  selfieFile: string;
  regNumber: string;
  vehicleCategory: string;
  makeAndModel: string;
  vehicleColor: string;
  rcOwnerName: string;
  ownerRelationship: OwnerRelationship;
  authNote: string;
  rcDocFile: string;
  vehiclePhotoFile: string;
  declarationChecked: boolean;
  useAutoApiCheck: boolean;
}

interface ManagerChecklist {
  idMatchesName: boolean;
  photoLegible: boolean;
  plateMatchesRc: boolean;
  vehicleGenuine: boolean;
}

type AppView =
  | "LANDING"
  | "CUSTOMER_DASHBOARD"
  | "FIND_PARKING"
  | "FIND_CHARGING"
  | "CHECKOUT"
  | "QR_SESSION"
  | "HOST_PORTAL"
  | "ADMIN_CONSOLE"
  | "SOCIETY_VERIFICATION";

type CustomerTab =
  | "DASHBOARD"
  | "BOOKINGS"
  | "VEHICLES"
  | "REVIEWS"
  | "SUPPORT"
  | "SETTINGS";

type HostTab = "DASHBOARD" | "ONBOARD" | "PRICING";
type AdminTab = "DASHBOARD" | "VERIFICATIONS" | "SOCIETY_QUEUE" | "AUDIT";

interface HistoryEntry {
  page: AppView;
  tab?: string;
  propertyId?: string;
  bookingId?: string;
  label: string;
}

interface ToastMessage {
  message: string;
  type: "success" | "error";
}

interface AiCheckResult {
  passed: boolean;
  score: number;
  flags: string[];
  note: string;
}

interface PricingBreakdown {
  surgeMultiplier: number;
  parkingCharge: number;
  chargingEst: number;
  platformFee: number;
  convenienceFee: number;
  subtotal: number;
  gstAmount: number;
  grandTotal: number;
}

// --- src/utils/crypto.ts ---

const GENESIS_AUDIT_HASH = "00000000000000000000000000000000";

/**
 * DEMO-ONLY DETERMINISTIC CHECKSUM for the tamper-evident DPDP audit chain UI.
 *
 * WARNING: This is NOT cryptographic SHA-256 or HMAC.
 * Production must use Web Crypto (`crypto.subtle.digest("SHA-256", ...)`) or
 * a server-side HMAC-SHA256 using a secret held exclusively on the backend.
 * Kept synchronous so offline demo hash-chain verification works without async state.
 */
function computeChainHash(
  prevHash: string,
  actor: string,
  action: string,
  entityId: string,
  timestamp: string,
  details: string
): string {
  const raw = `${prevHash}|${actor}|${action}|${entityId}|${timestamp}|${details}`;
  let h1 = 0xdeadbeef;
  let h2 = 0x41c6ce57;
  for (let i = 0; i < raw.length; i++) {
    const ch = raw.charCodeAt(i);
    h1 = Math.imul(h1 ^ ch, 2654435761);
    h2 = Math.imul(h2 ^ ch, 1597334677);
  }
  h1 =
    Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^
    Math.imul(h2 ^ (h2 >>> 13), 3266489909);
  h2 =
    Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^
    Math.imul(h1 ^ (h1 >>> 13), 3266489909);
  return (
    (h2 >>> 0).toString(16).padStart(8, "0") +
    (h1 >>> 0).toString(16).padStart(8, "0") +
    ((h1 ^ h2) >>> 0).toString(16).padStart(8, "0") +
    ((h1 + h2) >>> 0).toString(16).padStart(8, "0")
  );
}

/**
 * Verifies every entry in the demo audit log chain against `computeChainHash`.
 * Production verification must run against server-signed audit rows.
 */
function verifyAuditChain(entries: AuditEntry[]): boolean {
  for (let i = 0; i < entries.length; i++) {
    const row = entries[i];
    const expectedPrev =
      i === 0 ? GENESIS_AUDIT_HASH : entries[i - 1].entryHash;
    const recomputed = computeChainHash(
      expectedPrev,
      row.actor,
      row.action,
      row.entityId,
      row.timestamp,
      row.details
    );
    if (row.prevHash !== expectedPrev || row.entryHash !== recomputed) {
      return false;
    }
  }
  return true;
}

/**
 * Generates a unique per-instance garage vehicle ID so two cars of the same
 * EV catalog model never collide in state or React keys.
 */
function generateGarageId(): string {
  const t = Date.now().toString(36);
  const r = Math.random().toString(16).slice(2, 8);
  return `veh-${t}-${r}`;
}

/**
 * DEMO-ONLY QR TOKEN GENERATOR.
 * Produces a simulated `hmac_sha256_*` hex token for the frontend gate-scan UI.
 * Production must sign `{ bookingRef, slotCode, validFrom, validUntil, nonce }`
 * on the backend with a server-only `HMAC_QR_SECRET` (see `.env.example`).
 */
function generateDemoQrSignature(): string {
  const randomHex =
    Math.random().toString(16).slice(2, 18) +
    Math.random().toString(16).slice(2, 10);
  return `hmac_sha256_demo_${randomHex.slice(0, 24)}`;
}

// --- src/utils/validation.ts ---

/**
 * Client-side validation & sanitization utilities.
 *
 * PRODUCTION BOUNDARY:
 * Every file size limit, extension allowlist, filename sanitization, magic-byte
 * check, and Indian RTO/ID regex implemented here MUST be mirrored on the server
 * API. Client checks improve UX only and are never a security boundary.
 */

const MAX_UPLOAD_BYTES = 5 * 1024 * 1024; // 5 MB
const ALLOWED_UPLOAD_EXTENSIONS = ["jpg", "jpeg", "png", "pdf"] as const;

type AllowedUploadExtension = (typeof ALLOWED_UPLOAD_EXTENSIONS)[number];

/** Standard Indian RTO registration + BH-series plate regex. */
const INDIAN_RTO_PLATE_REGEX =
  /^([A-Z]{2}[0-9]{1,2}[A-Z]{0,3}[0-9]{4}|[0-9]{2}BH[0-9]{4}[A-Z]{1,2})$/;

const INDIAN_MOBILE_REGEX = /^[6-9]\d{9}$/;
const INDIAN_PINCODE_REGEX = /^[1-9][0-9]{5}$/;
const INDIAN_PAN_REGEX = /^[A-Z]{5}[0-9]{4}[A-Z]{1}$/;
const UNMASKED_AADHAAR_REGEX = /^\d{12}$/;

/** Normalizes a registration plate by stripping whitespace/hyphens and uppercasing. */
function normalizePlate(raw: string): string {
  return raw.replace(/[\s-]+/g, "").toUpperCase();
}

/** Validates an Indian RTO or Bharat (BH) series registration plate. */
function validateIndianPlate(raw: string): boolean {
  const cleaned = normalizePlate(raw);
  return INDIAN_RTO_PLATE_REGEX.test(cleaned);
}

function isValidIndianMobile(raw: string): boolean {
  return INDIAN_MOBILE_REGEX.test(raw.trim());
}

function isValidIndianPincode(raw: string): boolean {
  return INDIAN_PINCODE_REGEX.test(raw.trim());
}

function isValidPan(raw: string): boolean {
  return INDIAN_PAN_REGEX.test(raw.replace(/[\s-]/g, "").toUpperCase());
}

function isUnmaskedAadhaar(raw: string): boolean {
  return UNMASKED_AADHAAR_REGEX.test(raw.replace(/[\s-]/g, ""));
}

/**
 * Sanitizes an uploaded filename for safe UI display.
 * Strips null bytes, control chars, path separators (`/` and `\`),
 * and traversal sequences (`..`).
 *
 * Production server must additionally rename stored objects to server-generated
 * UUIDs rather than trusting any client filename.
 */
function sanitizeFileName(rawName: string): string {
  const stripped = rawName
    .replace(/[\x00-\x1f\x7f]/g, "")
    .replace(/[/\\]+/g, "_")
    .replace(/\.\.+/g, "_")
    .replace(/^\.+/, "")
    .trim();

  if (!stripped) return "upload";
  return stripped.slice(0, 120);
}

interface FileMetaValidationResult {
  ok: boolean;
  safeName?: string;
  ext?: string;
  sizeKb?: number;
  error?: string;
}

/**
 * Validates file size (non-empty, <= 5 MB), sanitizes the filename, and enforces
 * the allowed extension list (`jpg`, `jpeg`, `png`, `pdf`).
 * Production must enforce the exact same checks on the upload API.
 */
function validateUploadFileMeta(
  file: { name: string; size: number },
  allowedExtensions: readonly string[] = ALLOWED_UPLOAD_EXTENSIONS
): FileMetaValidationResult {
  if (!file || typeof file.size !== "number" || file.size <= 0) {
    return { ok: false, error: "Empty file rejected." };
  }
  if (file.size > MAX_UPLOAD_BYTES) {
    return { ok: false, error: "File exceeds 5 MB limit." };
  }

  const safeName = sanitizeFileName(file.name || "");
  const parts = safeName.split(".");
  const ext = parts.length > 1 ? (parts.pop() || "").toLowerCase() : "";

  if (!ext || !allowedExtensions.includes(ext)) {
    return {
      ok: false,
      error: "Only JPG, PNG or PDF files are accepted.",
    };
  }

  return {
    ok: true,
    safeName,
    ext,
    sizeKb: Math.max(1, Math.round(file.size / 1024)),
  };
}

/**
 * Checks leading file signature bytes (magic bytes) to catch spoofed extensions:
 * - JPEG: FF D8
 * - PNG:  89 50 4E 47
 * - PDF:  25 50 44 46 (%PDF)
 *
 * Production must perform full MIME sniffing and malware scanning server-side.
 */
function hasValidMagicBytes(bytes: Uint8Array, ext: string): boolean {
  const normalizedExt = ext.toLowerCase();
  if (normalizedExt === "jpg" || normalizedExt === "jpeg") {
    return bytes.length >= 2 && bytes[0] === 0xff && bytes[1] === 0xd8;
  }
  if (normalizedExt === "png") {
    return (
      bytes.length >= 4 &&
      bytes[0] === 0x89 &&
      bytes[1] === 0x50 &&
      bytes[2] === 0x4e &&
      bytes[3] === 0x47
    );
  }
  if (normalizedExt === "pdf") {
    return (
      bytes.length >= 4 &&
      bytes[0] === 0x25 && // %
      bytes[1] === 0x50 && // P
      bytes[2] === 0x44 && // D
      bytes[3] === 0x46 // F
    );
  }
  return false;
}

/**
 * Browser helper to inspect the first 4 bytes of a File/Blob.
 * Returns `true` when magic bytes match or if the runtime lacks `Blob.arrayBuffer`.
 */
async function validateFileMagicBytes(
  file: Blob,
  ext: string
): Promise<boolean> {
  if (typeof file.slice !== "function") return true;
  const headerSlice = file.slice(0, 4);
  if (typeof headerSlice.arrayBuffer !== "function") return true;
  const buffer = await headerSlice.arrayBuffer();
  return hasValidMagicBytes(new Uint8Array(buffer), ext);
}

// --- src/utils/pricing.ts ---

const PRICING_CONFIG = {
  SURGE_MULTIPLIER_PEAK: 1.15,
  SURGE_MULTIPLIER_NORMAL: 1.0,
  PLATFORM_FEE_RATE: 0.18,
  CHARGING_CONVENIENCE_FEE: 20,
  GST_RATE: 0.18,
} as const;

interface PricingInput {
  baseHourlyRate: number;
  ratePerKwh: number;
  durationHrs: number;
  estimatedKwh: number;
  mode: BookingMode;
  eventSurgeEnabled: boolean;
}

/**
 * Computes transparent booking pricing breakdown (parking, charging estimate,
 * platform & convenience fees, and 18% GST). Negative inputs are clamped to 0.
 */
function calculateBookingPricing({
  baseHourlyRate,
  ratePerKwh,
  durationHrs,
  estimatedKwh,
  mode,
  eventSurgeEnabled,
}: PricingInput): PricingBreakdown {
  const safeHourlyRate = Math.max(0, Number.isFinite(baseHourlyRate) ? baseHourlyRate : 0);
  const safeKwhRate = Math.max(0, Number.isFinite(ratePerKwh) ? ratePerKwh : 0);
  const safeDuration = Math.max(0, Number.isFinite(durationHrs) ? durationHrs : 0);
  const safeKwh = Math.max(0, Number.isFinite(estimatedKwh) ? estimatedKwh : 0);

  const surgeMultiplier = eventSurgeEnabled
    ? PRICING_CONFIG.SURGE_MULTIPLIER_PEAK
    : PRICING_CONFIG.SURGE_MULTIPLIER_NORMAL;

  const parkingCharge = Math.round(safeHourlyRate * safeDuration * surgeMultiplier);
  const chargingEst =
    mode === "PARK_CHARGE" ? Math.round(safeKwhRate * safeKwh) : 0;
  const platformFee = Math.round(parkingCharge * PRICING_CONFIG.PLATFORM_FEE_RATE);
  const convenienceFee =
    mode === "PARK_CHARGE" ? PRICING_CONFIG.CHARGING_CONVENIENCE_FEE : 0;
  const subtotal = parkingCharge + chargingEst + platformFee + convenienceFee;
  const gstAmount = Math.round(subtotal * PRICING_CONFIG.GST_RATE);
  const grandTotal = subtotal + gstAmount;

  return {
    surgeMultiplier,
    parkingCharge,
    chargingEst,
    platformFee,
    convenienceFee,
    subtotal,
    gstAmount,
    grandTotal,
  };
}

/** Masks an Indian registration plate for UI display (e.g., `MH12 •••• 4821`). */
function maskPlate(plate: string): string {
  return plate.replace(/^(.{4}).*(.{4})$/, "$1 •••• $2");
}

/**
 * Computes great-circle distance in kilometres between two WGS84 coordinates
 * using the Haversine formula (for live GPS discovery in production).
 */
function calculateHaversineDistanceKm(
  lat1: number,
  lon1: number,
  lat2: number,
  lon2: number
): number {
  const EARTH_RADIUS_KM = 6371;
  const toRad = (deg: number) => (deg * Math.PI) / 180;
  const dLat = toRad(lat2 - lat1);
  const dLon = toRad(lon2 - lon1);
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(toRad(lat1)) *
      Math.cos(toRad(lat2)) *
      Math.sin(dLon / 2) *
      Math.sin(dLon / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  return Number((EARTH_RADIUS_KM * c).toFixed(2));
}

// --- src/data/seedData.ts ---

const DEMO_USERS: Record<UserRole, User> = {
  CUSTOMER: {
    id: "usr-aarav",
    name: "Aarav Mehta",
    email: "aarav.mehta@pune-ev.in",
    role: "CUSTOMER",
  },
  HOST: {
    id: "usr-priya",
    name: "Priya Deshmukh",
    email: "priya@banerexecutive.in",
    role: "HOST",
  },
  ADMIN: {
    id: "usr-rohan",
    name: "Rohan Kulkarni",
    email: "rohan.ops@parkvolt.in",
    role: "ADMIN",
  },
};

const INDIAN_EV_CATALOG: EvSpec[] = [
  {
    id: "ev-nexon",
    make: "Tata",
    model: "Nexon EV LR",
    batteryKwh: 40.5,
    connectors: ["TYPE2", "CCS2"],
    maxAcKw: 7.2,
    maxDcKw: 50,
  },
  {
    id: "ev-tiago",
    make: "Tata",
    model: "Tiago EV XZ+",
    batteryKwh: 24.0,
    connectors: ["TYPE2", "CCS2"],
    maxAcKw: 7.2,
    maxDcKw: 25,
  },
  {
    id: "ev-mgzs",
    make: "MG",
    model: "ZS EV Exclusive",
    batteryKwh: 50.3,
    connectors: ["TYPE2", "CCS2"],
    maxAcKw: 7.4,
    maxDcKw: 76,
  },
  {
    id: "ev-xuv400",
    make: "Mahindra",
    model: "XUV400 EL Pro",
    batteryKwh: 39.4,
    connectors: ["TYPE2", "CCS2"],
    maxAcKw: 7.2,
    maxDcKw: 50,
  },
  {
    id: "ev-atto3",
    make: "BYD",
    model: "Atto 3 Extended",
    batteryKwh: 60.5,
    connectors: ["TYPE2", "CCS2"],
    maxAcKw: 7.0,
    maxDcKw: 80,
  },
  {
    id: "ev-leaf",
    make: "Nissan",
    model: "Leaf (Legacy Import)",
    batteryKwh: 40.0,
    connectors: ["CHADEMO"],
    maxAcKw: 6.6,
    maxDcKw: 50,
  },
];

const INITIAL_USER_VEHICLES: Vehicle[] = [
  {
    ...INDIAN_EV_CATALOG[0],
    garageId: "veh-default-nexon",
    plate: "MH12EV4821",
    isDefault: true,
  },
];

const INITIAL_PROPERTIES: Property[] = [
  {
    id: "prop-baner",
    name: "Baner Executive Suites & EV Hub",
    hostType: "HOTEL",
    locality: "Baner Road, Pune",
    address: "Plot 14, High Street Corridor, Baner, Pune 411045",
    distanceKm: 0.8,
    rating: 4.8,
    reviewCount: 342,
    chargeConfidence: 96,
    baseHourlyRate: 40,
    ratePerKwh: 12,
    hasParking: true,
    hasCharging: true,
    connectors: ["TYPE2", "CCS2"],
    powerKw: 7.4,
    covered: true,
    security24x7: true,
    stayBundlePreview: true,
    solarWindow: "10:00 – 16:00 (15% Solar Saver)",
    complementaryWindow: "Daytime Hotel Surplus (09:00 – 18:00)",
    status: "APPROVED",
    mapX: 32,
    mapY: 36,
    slots: [
      { id: "slot-b1", code: "B1-EV-01", type: "EV_BAY", status: "AVAILABLE" },
      { id: "slot-b2", code: "B1-EV-02", type: "EV_BAY", status: "AVAILABLE" },
    ],
    image:
      "https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&w=900&q=80",
    gallery: [
      "https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&w=900&q=80",
      "https://images.unsplash.com/photo-1593941707882-a5bba14938c7?auto=format&fit=crop&w=900&q=80",
      "https://images.unsplash.com/photo-1506521781263-d8422e82f27a?auto=format&fit=crop&w=900&q=80",
    ],
    reviews: [
      {
        user: "Sneha K.",
        rating: 5,
        date: "2 days ago",
        text: "Gate guard scanned my QR pass in 5 seconds. Type 2 charger delivered steady 7.1 kW while I had lunch.",
      },
      {
        user: "Vikram P.",
        rating: 5,
        date: "1 week ago",
        text: "Zero ICE-ing! Dedicated cones and clean basement bay.",
      },
    ],
  },
  {
    id: "prop-hinjewadi",
    name: "Hinjewadi Phase 2 TechPark Deck",
    hostType: "OFFICE",
    locality: "Hinjewadi, Pune",
    address: "Tower C Basement, Rajiv Gandhi Infotech Park, Pune 411057",
    distanceKm: 1.4,
    rating: 4.6,
    reviewCount: 218,
    chargeConfidence: 92,
    baseHourlyRate: 35,
    ratePerKwh: 11,
    hasParking: true,
    hasCharging: true,
    connectors: ["TYPE2", "BHARAT_AC001"],
    powerKw: 22.0,
    covered: true,
    security24x7: true,
    stayBundlePreview: false,
    solarWindow: "11:00 – 15:00 (Rooftop Solar)",
    complementaryWindow: "Night & Weekend Office Surplus (20:00 – 08:00)",
    status: "APPROVED",
    mapX: 66,
    mapY: 28,
    slots: [
      { id: "slot-h1", code: "P2-EV-04", type: "EV_BAY", status: "AVAILABLE" },
      { id: "slot-h2", code: "P2-EV-05", type: "EV_BAY", status: "AVAILABLE" },
    ],
    image:
      "https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=900&q=80",
    gallery: [
      "https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=900&q=80",
      "https://images.unsplash.com/photo-1593941707882-a5bba14938c7?auto=format&fit=crop&w=900&q=80",
    ],
    reviews: [
      {
        user: "Aditya R.",
        rating: 5,
        date: "4 days ago",
        text: "Great overnight charging for nearby apartment dwellers. Very reliable.",
      },
    ],
  },
  {
    id: "prop-kp",
    name: "Koregaon Park Boutique Courtyard",
    hostType: "HOTEL",
    locality: "Koregaon Park, Pune",
    address: "Lane 7, North Main Road, Koregaon Park, Pune 411001",
    distanceKm: 2.1,
    rating: 4.7,
    reviewCount: 410,
    chargeConfidence: 94,
    baseHourlyRate: 50,
    ratePerKwh: 14,
    hasParking: true,
    hasCharging: true,
    connectors: ["TYPE2", "CCS2"],
    powerKw: 30.0,
    covered: true,
    security24x7: true,
    stayBundlePreview: true,
    solarWindow: "10:00 – 16:00 (Solar Saver)",
    complementaryWindow: "Daytime Hospitality Surplus (10:00 – 17:00)",
    status: "APPROVED",
    mapX: 54,
    mapY: 64,
    slots: [
      { id: "slot-k1", code: "KP-EV-01", type: "EV_BAY", status: "AVAILABLE" },
    ],
    image:
      "https://images.unsplash.com/photo-1582719508461-905c673771fd?auto=format&fit=crop&w=900&q=80",
    gallery: [
      "https://images.unsplash.com/photo-1582719508461-905c673771fd?auto=format&fit=crop&w=900&q=80",
      "https://images.unsplash.com/photo-1506521781263-d8422e82f27a?auto=format&fit=crop&w=900&q=80",
    ],
    reviews: [
      {
        user: "Meera D.",
        rating: 5,
        date: "5 days ago",
        text: "Premium hospitality experience. Stay + Park + Charge preview worked seamlessly.",
      },
    ],
  },
  {
    id: "prop-viman",
    name: "Viman Nagar Galleria Mall EV Bay",
    hostType: "MALL",
    locality: "Viman Nagar, Pune",
    address: "Nagar Road, Near Airport Approach, Viman Nagar, Pune 411014",
    distanceKm: 3.2,
    rating: 4.5,
    reviewCount: 289,
    chargeConfidence: 89,
    baseHourlyRate: 45,
    ratePerKwh: 13,
    hasParking: true,
    hasCharging: true,
    connectors: ["CCS2", "CHADEMO"],
    powerKw: 60.0,
    covered: false,
    security24x7: true,
    stayBundlePreview: false,
    solarWindow: "10:30 – 15:30",
    complementaryWindow: "Weekday Morning Surplus (09:00 – 13:00)",
    status: "APPROVED",
    mapX: 74,
    mapY: 54,
    slots: [
      { id: "slot-v1", code: "G1-DC-02", type: "EV_BAY", status: "AVAILABLE" },
    ],
    image:
      "https://images.unsplash.com/photo-1519567241046-7f570eee3ce6?auto=format&fit=crop&w=900&q=80",
    gallery: [
      "https://images.unsplash.com/photo-1519567241046-7f570eee3ce6?auto=format&fit=crop&w=900&q=80",
    ],
    reviews: [
      {
        user: "Rohan S.",
        rating: 4,
        date: "1 week ago",
        text: "Fast 60 kW DC charger near Pune airport. Open-air bay.",
      },
    ],
  },
  {
    id: "prop-fc-parking",
    name: "FC Road Central Multi-Level Deck",
    hostType: "COMMERCIAL",
    locality: "Shivajinagar / FC Road, Pune",
    address: "Fergusson College Road, Near Goodluck Chowk, Pune 411004",
    distanceKm: 1.6,
    rating: 4.6,
    reviewCount: 194,
    chargeConfidence: 91,
    baseHourlyRate: 30,
    ratePerKwh: 0,
    hasParking: true,
    hasCharging: false,
    connectors: [],
    powerKw: 0,
    covered: true,
    security24x7: true,
    stayBundlePreview: false,
    solarWindow: "N/A",
    complementaryWindow: "All-Day Shopping & Dining Parking (08:00 – 23:00)",
    status: "APPROVED",
    mapX: 46,
    mapY: 48,
    slots: [
      { id: "slot-fc1", code: "L2-P-14", type: "STANDARD", status: "AVAILABLE" },
    ],
    image:
      "https://images.unsplash.com/photo-1506521781263-d8422e82f27a?auto=format&fit=crop&w=900&q=80",
    gallery: [
      "https://images.unsplash.com/photo-1506521781263-d8422e82f27a?auto=format&fit=crop&w=900&q=80",
    ],
    reviews: [
      {
        user: "Karan M.",
        rating: 5,
        date: "3 days ago",
        text: "Clean covered deck right off FC Road with fast QR gate entry.",
      },
    ],
  },
  {
    id: "prop-wagholi-parking",
    name: "Wagholi Kesnand Plaza Parking",
    hostType: "MALL",
    locality: "Wagholi, Pune",
    address: "Nagar Road, Near Ivy Estate, Wagholi, Pune 412207",
    distanceKm: 0.9,
    rating: 4.5,
    reviewCount: 128,
    chargeConfidence: 90,
    baseHourlyRate: 25,
    ratePerKwh: 0,
    hasParking: true,
    hasCharging: false,
    connectors: [],
    powerKw: 0,
    covered: true,
    security24x7: true,
    stayBundlePreview: false,
    solarWindow: "N/A",
    complementaryWindow: "24/7 Guarded Basement Parking",
    status: "APPROVED",
    mapX: 84,
    mapY: 42,
    slots: [
      { id: "slot-wg1", code: "B1-P-08", type: "STANDARD", status: "AVAILABLE" },
    ],
    image:
      "https://images.unsplash.com/photo-1590674899484-d5640e854abe?auto=format&fit=crop&w=900&q=80",
    gallery: [
      "https://images.unsplash.com/photo-1590674899484-d5640e854abe?auto=format&fit=crop&w=900&q=80",
    ],
    reviews: [
      {
        user: "Neha J.",
        rating: 5,
        date: "6 days ago",
        text: "Very easy to find along Nagar Road with plenty of wide bays.",
      },
    ],
  },
];

const INITIAL_PENDING_VERIFICATIONS: PendingVerification[] = [
  {
    id: "ver-01",
    propertyName: "Wakad Civic Hospital Visitor Deck",
    hostName: "Sahyadri Facilities Pvt Ltd",
    hostType: "HOSPITAL",
    locality: "Wakad, Pune",
    address: "Datta Mandir Road, Wakad, Pune 411057",
    baseHourlyRate: 30,
    ratePerKwh: 11,
    connectors: ["TYPE2"],
    powerKw: 7.4,
    covered: true,
    aiFlags: ["CLEAR_BAY_LINES", "CHARGER_UNIT_DETECTED"],
    aiScore: 91,
    submittedAt: "2 hours ago",
    status: "PENDING_VERIFICATION",
    image:
      "https://images.unsplash.com/photo-1587351021759-3e566b6af7cc?auto=format&fit=crop&w=900&q=80",
  },
];

const INITIAL_BOOKINGS: Booking[] = [
  {
    id: "bk-1001",
    ref: "PV-2026-8412",
    propertyId: "prop-baner",
    propertyName: "Baner Executive Suites & EV Hub",
    locality: "Baner Road, Pune",
    slotCode: "B1-EV-01",
    date: "Today",
    startTime: "14:00",
    endTime: "17:00",
    durationHrs: 3,
    mode: "PARK_CHARGE",
    connector: "TYPE2 · 7.4 kW",
    vehicleLabel: "Tata Nexon EV LR (MH12 •••• 4821)",
    parkingFee: 120,
    chargingEst: 180,
    platformFee: 24,
    convenienceFee: 20,
    gst: 62,
    totalAmount: 406,
    status: "CONFIRMED",
    qrSignature: "hmac_sha256_9f8a7c3d2e1b0a4f6e8d9c2b1a3f5e7d",
    qrUsedAt: null,
    image:
      "https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&w=400&q=80",
  },
  {
    id: "bk-1000",
    ref: "PV-2026-7930",
    propertyId: "prop-kp",
    propertyName: "Koregaon Park Boutique Courtyard",
    locality: "Koregaon Park, Pune",
    slotCode: "KP-EV-01",
    date: "3 days ago",
    startTime: "11:00",
    endTime: "13:00",
    durationHrs: 2,
    mode: "PARK_CHARGE",
    connector: "CCS2 · 30 kW",
    vehicleLabel: "Tata Nexon EV LR (MH12 •••• 4821)",
    parkingFee: 100,
    chargingEst: 210,
    platformFee: 20,
    convenienceFee: 20,
    gst: 63,
    totalAmount: 413,
    status: "COMPLETED",
    qrSignature: "hmac_sha256_4b2c8e1f7a9d3c5b2e1a6f8c0d4e9a1b",
    qrUsedAt: "10:55 IST",
    image:
      "https://images.unsplash.com/photo-1582719508461-905c673771fd?auto=format&fit=crop&w=400&q=80",
  },
];

const INITIAL_AUDIT_LOGS: AuditEntry[] = (() => {
  const t1 = "2026-12-06T09:12:00Z";
  const e1Hash = computeChainHash(
    GENESIS_AUDIT_HASH,
    "usr-aarav",
    "DPDP_CONSENT_GRANTED",
    "consent-v2.0",
    t1,
    "Essential booking + AES-256-GCM plate encryption accepted"
  );
  const t2 = "2026-12-06T10:05:14Z";
  const e2Hash = computeChainHash(
    e1Hash,
    "usr-aarav",
    "BOOKING_CONFIRMED",
    "PV-2026-8412",
    t2,
    "Atomic GIST lock acquired for Baner Executive Suites B1-EV-01"
  );
  const t3 = "2026-12-06T10:05:15Z";
  const e3Hash = computeChainHash(
    e2Hash,
    "SYSTEM",
    "QR_TOKEN_ISSUED",
    "PV-2026-8412",
    t3,
    "HMAC-SHA256 time-bound token issued (valid 13:45–17:30 IST)"
  );
  return [
    {
      seq: 1,
      actor: "usr-aarav",
      action: "DPDP_CONSENT_GRANTED",
      entityId: "consent-v2.0",
      timestamp: t1,
      details: "Essential booking + AES-256-GCM plate encryption accepted",
      prevHash: GENESIS_AUDIT_HASH,
      entryHash: e1Hash,
    },
    {
      seq: 2,
      actor: "usr-aarav",
      action: "BOOKING_CONFIRMED",
      entityId: "PV-2026-8412",
      timestamp: t2,
      details: "Atomic GIST lock acquired for Baner Executive Suites B1-EV-01",
      prevHash: e1Hash,
      entryHash: e2Hash,
    },
    {
      seq: 3,
      actor: "SYSTEM",
      action: "QR_TOKEN_ISSUED",
      entityId: "PV-2026-8412",
      timestamp: t3,
      details: "HMAC-SHA256 time-bound token issued (valid 13:45–17:30 IST)",
      prevHash: e2Hash,
      entryHash: e3Hash,
    },
  ];
})();

const INITIAL_SOCIETY_FORM: SocietyFormState = {
  fullLegalName: "Aarav Mehta",
  mobileNumber: "9823011223",
  otpSent: false,
  otpInput: "",
  otpVerified: false,
  email: "aarav.mehta@pune-ev.in",
  idType: "DRIVING_LICENCE",
  idNumber: "",
  idFrontFile: "",
  idBackFile: "",
  sameAsIdAddress: true,
  addressLine: "Flat 402, Emerald Residency, Baner",
  pincode: "411045",
  addressProofFile: "",
  selfieFile: "",
  regNumber: "MH12EV4821",
  vehicleCategory: "EV_CAR",
  makeAndModel: "Tata Nexon EV LR",
  vehicleColor: "Signature Teal",
  rcOwnerName: "Aarav Mehta",
  ownerRelationship: "SELF",
  authNote: "",
  rcDocFile: "",
  vehiclePhotoFile: "",
  declarationChecked: false,
  useAutoApiCheck: false,
};

const INITIAL_SOCIETY_SUBMISSIONS: SocietySubmission[] = [
  {
    id: "soc-ver-101",
    applicantName: "Sneha Kulkarni",
    mobile: "9890123456",
    idType: "DRIVING_LICENCE",
    idLast4: "8841",
    regNumber: "MH12TR9042",
    makeAndModel: "MG ZS EV Exclusive",
    vehicleColor: "Glaze Red",
    rcOwnerName: "Sneha Kulkarni",
    ownerRelationship: "SELF",
    submittedAt: "45 mins ago",
    status: "PENDING_REVIEW",
    apiMatchScore: 94,
    isCurrentUser: false,
  },
];

// --- src/hooks/useNavHistory.ts ---

function useNavHistory(applyHistoryEntry: (entry: HistoryEntry) => void) {
  const [history, setHistory] = useState<HistoryEntry[]>([
    { page: "LANDING", label: "Home" },
  ]);
  const [historyIndex, setHistoryIndex] = useState(0);

  // Keep latest history snapshot in a ref so navigateTo and keydown listeners remain stable.
  const historyRef = useRef({ history, historyIndex });
  historyRef.current = { history, historyIndex };

  const navigateTo = useCallback(
    (entry: HistoryEntry) => {
      const { history: h, historyIndex: idx } = historyRef.current;
      const trimmed = h.slice(0, idx + 1);
      const current = trimmed[trimmed.length - 1];
      if (
        current &&
        current.page === entry.page &&
        current.tab === entry.tab &&
        current.propertyId === entry.propertyId &&
        current.bookingId === entry.bookingId
      ) {
        applyHistoryEntry(entry);
        return;
      }
      const nextHistory = [...trimmed, entry];
      const nextIndex = nextHistory.length - 1;
      historyRef.current = { history: nextHistory, historyIndex: nextIndex };
      setHistory(nextHistory);
      setHistoryIndex(nextIndex);
      applyHistoryEntry(entry);
    },
    [applyHistoryEntry]
  );

  const goBack = useCallback(() => {
    const { history: h, historyIndex: idx } = historyRef.current;
    if (idx <= 0) return;
    const nextIdx = idx - 1;
    setHistoryIndex(nextIdx);
    applyHistoryEntry(h[nextIdx]);
  }, [applyHistoryEntry]);

  const goForward = useCallback(() => {
    const { history: h, historyIndex: idx } = historyRef.current;
    if (idx >= h.length - 1) return;
    const nextIdx = idx + 1;
    setHistoryIndex(nextIdx);
    applyHistoryEntry(h[nextIdx]);
  }, [applyHistoryEntry]);

  // Attach Alt+Arrow navigation once; handlers read latest state via ref.
  useEffect(() => {
    const onKeyDown = (e: KeyboardEvent) => {
      if (e.altKey && e.key === "ArrowLeft") {
        e.preventDefault();
        goBack();
      } else if (e.altKey && e.key === "ArrowRight") {
        e.preventDefault();
        goForward();
      }
    };
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  }, [goBack, goForward]);

  return {
    history,
    historyIndex,
    currentLabel: history[historyIndex]?.label || "ParkVolt",
    canGoBack: historyIndex > 0,
    canGoForward: historyIndex < history.length - 1,
    navigateTo,
    goBack,
    goForward,
  };
}

// --- src/hooks/useDiscoveryFilters.ts ---

type SortByOption = "RECOMMENDED" | "LOWEST_PRICE" | "HIGHEST_CONFIDENCE" | "CLOSEST";
type ChargingPowerFilter = "ALL" | "AC" | "DC_FAST";

function useDiscoveryFilters(
  properties: Property[],
  activeVehicle: Vehicle | undefined
) {
  const [searchQuery, setSearchQuery] = useState("Pune, Maharashtra");
  const [needCharging, setNeedCharging] = useState(true);
  const [selectedConnectors, setSelectedConnectors] = useState<ConnectorType[]>([
    "TYPE2",
    "CCS2",
  ]);
  const [maxPrice, setMaxPrice] = useState(100);
  const [coveredOnly, setCoveredOnly] = useState(false);
  const [compatibleOnly, setCompatibleOnly] = useState(false);
  const [sortBy, setSortBy] = useState<SortByOption>("RECOMMENDED");
  const [selectedMapPropId, setSelectedMapPropId] = useState("prop-baner");

  // Dedicated Find Parking ("Where are you going?") & Find Charging states
  const [parkingDestination, setParkingDestination] = useState("");
  const [parkingDestinationSubmitted, setParkingDestinationSubmitted] =
    useState(false);
  const [parkingArrivalLabel, setParkingArrivalLabel] = useState(
    "Today · Now – +3 hrs"
  );
  const [chargingPowerFilter, setChargingPowerFilter] =
    useState<ChargingPowerFilter>("ALL");
  const [solarOnlyFilter, setSolarOnlyFilter] = useState(false);

  const isCompatible = useCallback(
    (prop: Property) => {
      if (!prop.hasCharging) return false;
      if (!activeVehicle) return true;
      return prop.connectors.some((c) => activeVehicle.connectors.includes(c));
    },
    [activeVehicle]
  );

  const approvedProperties = useMemo(
    () => properties.filter((p) => p.status === "APPROVED"),
    [properties]
  );

  // Parking spots for the Find Parking dashboard (filtered by destination & parking prefs)
  const parkingResults = useMemo(() => {
    const dest = parkingDestination.trim().toLowerCase();
    return approvedProperties
      .filter((p) => p.hasParking !== false)
      .filter((p) => {
        if (
          dest &&
          !dest.includes("pune") &&
          !dest.includes("all") &&
          !p.name.toLowerCase().includes(dest) &&
          !p.locality.toLowerCase().includes(dest) &&
          !p.address.toLowerCase().includes(dest)
        ) {
          return false;
        }
        if (p.baseHourlyRate > maxPrice) return false;
        if (coveredOnly && !p.covered) return false;
        return true;
      })
      .sort((a, b) => {
        if (sortBy === "LOWEST_PRICE") return a.baseHourlyRate - b.baseHourlyRate;
        if (sortBy === "HIGHEST_CONFIDENCE")
          return b.chargeConfidence - a.chargeConfidence;
        if (sortBy === "CLOSEST") return a.distanceKm - b.distanceKm;
        return a.distanceKm - b.distanceKm;
      });
  }, [approvedProperties, parkingDestination, maxPrice, coveredOnly, sortBy]);

  // Charging hubs for the Find Charging Point dashboard
  const chargingResults = useMemo(() => {
    const q = searchQuery.trim().toLowerCase();
    return approvedProperties
      .filter((p) => p.hasCharging)
      .filter((p) => {
        if (
          q &&
          !q.includes("pune") &&
          !p.name.toLowerCase().includes(q) &&
          !p.locality.toLowerCase().includes(q)
        ) {
          return false;
        }
        if (
          selectedConnectors.length > 0 &&
          !p.connectors.some((c) => selectedConnectors.includes(c))
        ) {
          return false;
        }
        if (chargingPowerFilter === "AC" && p.powerKw > 22) return false;
        if (chargingPowerFilter === "DC_FAST" && p.powerKw < 25) return false;
        if (compatibleOnly && !isCompatible(p)) return false;
        if (solarOnlyFilter && !p.solarWindow?.toLowerCase().includes("solar")) {
          return false;
        }
        return true;
      })
      .sort((a, b) => {
        if (sortBy === "LOWEST_PRICE") return a.ratePerKwh - b.ratePerKwh;
        if (sortBy === "HIGHEST_CONFIDENCE")
          return b.chargeConfidence - a.chargeConfidence;
        if (sortBy === "CLOSEST") return a.distanceKm - b.distanceKm;
        return b.chargeConfidence * b.rating - a.chargeConfidence * a.rating;
      });
  }, [
    approvedProperties,
    searchQuery,
    selectedConnectors,
    chargingPowerFilter,
    compatibleOnly,
    solarOnlyFilter,
    sortBy,
    isCompatible,
  ]);

  // Hubs where BOTH Parking and EV Charging are available at the same place
  const bothAvailableHubs = useMemo(
    () =>
      approvedProperties.filter(
        (p) => p.hasParking !== false && p.hasCharging
      ),
    [approvedProperties]
  );

  const resetParkingFilters = useCallback(() => {
    setMaxPrice(100);
    setCoveredOnly(false);
    setParkingDestination("");
  }, []);

  const resetChargingFilters = useCallback(() => {
    setSelectedConnectors(["TYPE2", "CCS2"]);
    setChargingPowerFilter("ALL");
    setCompatibleOnly(false);
    setSolarOnlyFilter(false);
  }, []);

  return {
    searchQuery,
    setSearchQuery,
    needCharging,
    setNeedCharging,
    selectedConnectors,
    setSelectedConnectors,
    maxPrice,
    setMaxPrice,
    coveredOnly,
    setCoveredOnly,
    compatibleOnly,
    setCompatibleOnly,
    sortBy,
    setSortBy,
    selectedMapPropId,
    setSelectedMapPropId,
    parkingDestination,
    setParkingDestination,
    parkingDestinationSubmitted,
    setParkingDestinationSubmitted,
    parkingArrivalLabel,
    setParkingArrivalLabel,
    chargingPowerFilter,
    setChargingPowerFilter,
    solarOnlyFilter,
    setSolarOnlyFilter,
    isCompatible,
    approvedProperties,
    parkingResults,
    chargingResults,
    bothAvailableHubs,
    resetParkingFilters,
    resetChargingFilters,
  };
}

// --- src/hooks/useCheckout.ts ---

interface UseCheckoutParams {
  activeView: AppView;
  properties: Property[];
  activeVehicle: Vehicle;
  eventSurgeEnabled: boolean;
  navigateTo: (entry: HistoryEntry) => void;
  setBookings: React.Dispatch<React.SetStateAction<Booking[]>>;
  setActiveBookingId: React.Dispatch<React.SetStateAction<string>>;
  appendAudit: (
    action: string,
    entityId: string,
    details: string,
    actorOverride?: string
  ) => void;
  showToast: (message: string, type?: "success" | "error") => void;
}

function useCheckout({
  activeView,
  properties,
  activeVehicle,
  eventSurgeEnabled,
  navigateTo,
  setBookings,
  setActiveBookingId,
  appendAudit,
  showToast,
}: UseCheckoutParams) {
  const [selectedPropertyId, setSelectedPropertyId] = useState("prop-baner");
  const [checkoutDuration, setCheckoutDuration] = useState(3);
  const [checkoutKwh, setCheckoutKwh] = useState(15);
  const [checkoutMode, setCheckoutMode] = useState<BookingMode>("PARK_CHARGE");
  const [paymentMethod, setPaymentMethod] = useState<PaymentMethod>("UPI");
  const [holdSecondsLeft, setHoldSecondsLeft] = useState(600);
  const [isPaying, setIsPaying] = useState(false);

  const selectedProperty = useMemo(
    () => properties.find((p) => p.id === selectedPropertyId) || properties[0],
    [properties, selectedPropertyId]
  );

  // 10-minute atomic bay hold countdown while viewing CHECKOUT
  useEffect(() => {
    if (activeView !== "CHECKOUT") return;
    setHoldSecondsLeft(600);
    const id = setInterval(() => {
      setHoldSecondsLeft((s) => (s > 0 ? s - 1 : 0));
    }, 1000);
    return () => clearInterval(id);
  }, [activeView, selectedPropertyId]);

  const openPropertyCheckout = useCallback(
    (prop: Property, preferredMode?: BookingMode) => {
      setSelectedPropertyId(prop.id);
      const modeToUse: BookingMode = !prop.hasCharging
        ? "PARK_ONLY"
        : preferredMode || "PARK_CHARGE";
      setCheckoutMode(modeToUse);
      navigateTo({
        page: "CHECKOUT",
        propertyId: prop.id,
        label: prop.name,
      });
    },
    [navigateTo]
  );

  const pricing = useMemo(
    () =>
      calculateBookingPricing({
        baseHourlyRate: selectedProperty.baseHourlyRate,
        ratePerKwh: selectedProperty.ratePerKwh,
        durationHrs: checkoutDuration,
        estimatedKwh: checkoutKwh,
        mode: checkoutMode,
        eventSurgeEnabled,
      }),
    [
      selectedProperty.baseHourlyRate,
      selectedProperty.ratePerKwh,
      checkoutDuration,
      checkoutKwh,
      checkoutMode,
      eventSurgeEnabled,
    ]
  );

  const handleConfirmPayment = useCallback(() => {
    if (holdSecondsLeft === 0) {
      showToast("10-minute bay hold expired. Please refresh slot lock.", "error");
      return;
    }
    setIsPaying(true);
    setTimeout(() => {
      const ref = `PV-2026-${Math.floor(1000 + Math.random() * 9000)}`;
      const newBooking: Booking = {
        id: `bk-${Date.now()}`,
        ref,
        propertyId: selectedProperty.id,
        propertyName: selectedProperty.name,
        locality: selectedProperty.locality,
        slotCode: selectedProperty.slots[0]?.code || "B1-EV-01",
        date: "Today",
        startTime: "16:00",
        endTime: `${16 + checkoutDuration}:00`,
        durationHrs: checkoutDuration,
        mode: checkoutMode,
        connector: selectedProperty.hasCharging
          ? `${selectedProperty.connectors[0]} · ${selectedProperty.powerKw} kW`
          : "Parking Bay Only",
        vehicleLabel: `${activeVehicle.make} ${activeVehicle.model} (${maskPlate(
          activeVehicle.plate
        )})`,
        parkingFee: pricing.parkingCharge,
        chargingEst: pricing.chargingEst,
        platformFee: pricing.platformFee,
        convenienceFee: pricing.convenienceFee,
        gst: pricing.gstAmount,
        totalAmount: pricing.grandTotal,
        status: "CONFIRMED",
        // Demo-only simulated HMAC token; production signs via server HMAC_QR_SECRET
        qrSignature: generateDemoQrSignature(),
        qrUsedAt: null,
        image: selectedProperty.image,
      };
      setBookings((prev) => [newBooking, ...prev]);
      setActiveBookingId(newBooking.id);
      setIsPaying(false);
      appendAudit(
        "BOOKING_CONFIRMED",
        ref,
        `Razorpay Sandbox (${paymentMethod}) ₹${pricing.grandTotal} captured; GIST lock confirmed`
      );
      navigateTo({
        page: "QR_SESSION",
        bookingId: newBooking.id,
        label: `QR Pass · ${ref}`,
      });
      showToast(`Booking ${ref} confirmed! Signed QR token issued.`);
    }, 850);
  }, [
    holdSecondsLeft,
    selectedProperty,
    checkoutDuration,
    checkoutMode,
    activeVehicle,
    pricing,
    paymentMethod,
    setBookings,
    setActiveBookingId,
    appendAudit,
    navigateTo,
    showToast,
  ]);

  return {
    selectedPropertyId,
    setSelectedPropertyId,
    selectedProperty,
    checkoutDuration,
    setCheckoutDuration,
    checkoutKwh,
    setCheckoutKwh,
    checkoutMode,
    setCheckoutMode,
    paymentMethod,
    setPaymentMethod,
    holdSecondsLeft,
    isPaying,
    pricing,
    openPropertyCheckout,
    handleConfirmPayment,
  };
}

// --- src/hooks/useSocietyVerification.ts ---

interface UseSocietyVerificationParams {
  currentUser: User | null;
  appendAudit: (
    action: string,
    entityId: string,
    details: string,
    actorOverride?: string
  ) => void;
  showToast: (message: string, type?: "success" | "error") => void;
}

function useSocietyVerification({
  currentUser,
  appendAudit,
  showToast,
}: UseSocietyVerificationParams) {
  const [societyStep, setSocietyStep] = useState(1);
  const [societyVerifStatus, setSocietyVerifStatus] =
    useState<SocietyVerificationStatus>("NOT_STARTED");
  const [societyConsentChecked, setSocietyConsentChecked] = useState(false);
  const [showPrivacyDrawer, setShowPrivacyDrawer] = useState(false);
  const [societyForm, setSocietyForm] =
    useState<SocietyFormState>(INITIAL_SOCIETY_FORM);
  const [societyErrors, setSocietyErrors] = useState<Record<string, string | undefined>>({});
  const [societyFlaggedReasons, setSocietyFlaggedReasons] = useState<string[]>([]);
  const [societySubmissions, setSocietySubmissions] = useState<SocietySubmission[]>(
    INITIAL_SOCIETY_SUBMISSIONS
  );
  const [selectedSocietyReviewId, setSelectedSocietyReviewId] =
    useState("soc-ver-101");
  const [managerChecklist, setManagerChecklist] = useState<ManagerChecklist>({
    idMatchesName: false,
    photoLegible: false,
    plateMatchesRc: false,
    vehicleGenuine: false,
  });
  const [managerDecisionNote, setManagerDecisionNote] = useState("");
  const [selectedActionReason, setSelectedActionReason] =
    useState("RC_UNREADABLE");

  const validateSocietyIdentityStep = useCallback(() => {
    const errs: Record<string, string | undefined> = {};
    if (
      !societyForm.fullLegalName.trim() ||
      societyForm.fullLegalName.trim().length < 2
    ) {
      errs.fullLegalName = "Enter your full legal name as printed on your ID.";
    }
    if (!isValidIndianMobile(societyForm.mobileNumber)) {
      errs.mobileNumber = "Enter a valid 10-digit Indian mobile number.";
    }
    if (!societyForm.otpVerified) {
      errs.otp = "Please verify your mobile number via OTP before continuing.";
    }
    const cleanId = societyForm.idNumber.replace(/[\s-]/g, "").toUpperCase();
    if (!cleanId || cleanId.length < 6) {
      errs.idNumber = "Enter a valid government ID number.";
    } else if (isUnmaskedAadhaar(cleanId)) {
      errs.idNumber =
        "Unmasked 12-digit Aadhaar numbers are blocked under UIDAI rules. Use Driving Licence, Passport, PAN, or Voter ID.";
    } else if (societyForm.idType === "PAN" && !isValidPan(cleanId)) {
      errs.idNumber = "Invalid PAN format (e.g., ABCDE1234F).";
    }
    if (!societyForm.idFrontFile) {
      errs.idFrontFile =
        "Upload the front of your Government ID (or use Quick Sample).";
    }
    if (!isValidIndianPincode(societyForm.pincode)) {
      errs.pincode = "Enter a valid 6-digit Indian pincode.";
    }
    if (!societyForm.sameAsIdAddress && !societyForm.addressProofFile) {
      errs.addressProofFile = "Upload an address proof document.";
    }
    setSocietyErrors(errs);
    return Object.keys(errs).length === 0;
  }, [societyForm]);

  const validateSocietyVehicleStep = useCallback(() => {
    const errs: Record<string, string | undefined> = {};
    if (!validateIndianPlate(societyForm.regNumber)) {
      errs.regNumber =
        "Enter a valid Indian RTO plate (e.g., MH12EV4821 or 24BH1234AB).";
    }
    if (!societyForm.makeAndModel.trim()) {
      errs.makeAndModel = "Specify your vehicle make and model.";
    }
    if (!societyForm.rcOwnerName.trim()) {
      errs.rcOwnerName = "Enter the registered owner name from the RC.";
    }
    if (!societyForm.rcDocFile) {
      errs.rcDocFile = "Upload the Vehicle Registration Certificate (RC).";
    }
    if (!societyForm.vehiclePhotoFile) {
      errs.vehiclePhotoFile =
        "Upload a clear front vehicle photo showing the licence plate.";
    }
    setSocietyErrors(errs);
    return Object.keys(errs).length === 0;
  }, [societyForm]);

  /**
   * Client-side upload validation:
   * - rejects 0-byte and >5 MB files
   * - enforces jpg/jpeg/png/pdf allowlist
   * - sanitizes display filename (no ../, null bytes, path separators)
   * - verifies leading magic bytes (JPEG FF D8, PNG 89 50 4E 47, PDF %PDF)
   * - clears <input type="file"> value in finally
   *
   * PRODUCTION NOTE: The upload API must mirror every check above server-side,
   * perform full MIME/malware scanning, and store objects under UUID keys.
   */
  const handleSocietyFileAttach = useCallback(
    async (
      field: keyof Pick<
        SocietyFormState,
        | "idFrontFile"
        | "idBackFile"
        | "addressProofFile"
        | "selfieFile"
        | "rcDocFile"
        | "vehiclePhotoFile"
      >,
      event: React.ChangeEvent<HTMLInputElement>
    ) => {
      const inputEl = event.target;
      const file = inputEl.files?.[0];
      if (!file) return;
      try {
        const meta = validateUploadFileMeta(file);
        if (!meta.ok || !meta.ext || !meta.safeName || !meta.sizeKb) {
          showToast(meta.error || "Invalid file.", "error");
          return;
        }
        const magicOk = await validateFileMagicBytes(file, meta.ext);
        if (!magicOk) {
          showToast(
            `File content does not match .${meta.ext.toUpperCase()} signature.`,
            "error"
          );
          return;
        }
        setSocietyForm((prev) => ({
          ...prev,
          [field]: `${meta.safeName} (${meta.sizeKb} KB)`,
        }));
        setSocietyErrors((prev) => ({ ...prev, [field]: undefined }));
      } finally {
        // Allow re-selecting the same file after rejection or update
        inputEl.value = "";
      }
    },
    [showToast]
  );

  const handleSubmitSocietyVerification = useCallback(() => {
    if (!societyForm.declarationChecked) {
      showToast(
        "Please accept the authenticity declaration before submitting.",
        "error"
      );
      return;
    }
    const cleanId = societyForm.idNumber.replace(/[\s-]/g, "").toUpperCase();
    const cleanPlate = normalizePlate(societyForm.regNumber);
    const subId = `soc-ver-${Date.now()}`;
    const isInstant = societyForm.useAutoApiCheck;
    const nextStatus = isInstant ? "VERIFIED" : "PENDING_REVIEW";

    const newSubmission: SocietySubmission = {
      id: subId,
      applicantName: societyForm.fullLegalName.trim(),
      mobile: societyForm.mobileNumber.trim(),
      idType: societyForm.idType,
      idLast4: cleanId.slice(-4),
      regNumber: cleanPlate,
      makeAndModel: societyForm.makeAndModel.trim(),
      vehicleColor: societyForm.vehicleColor,
      rcOwnerName: societyForm.rcOwnerName.trim(),
      ownerRelationship: societyForm.ownerRelationship,
      submittedAt: "Just now",
      status: nextStatus,
      apiMatchScore: isInstant ? 98 : 88,
      isCurrentUser: true,
    };

    setSocietySubmissions((prev) => [
      newSubmission,
      ...prev.filter((s) => !s.isCurrentUser),
    ]);
    setSelectedSocietyReviewId(subId);
    setSocietyVerifStatus(nextStatus);
    setSocietyFlaggedReasons([]);
    setSocietyStep(5);

    appendAudit(
      isInstant ? "SOCIETY_VERIF_AUTO_APPROVED" : "SOCIETY_VERIF_SUBMITTED",
      subId,
      isInstant
        ? `DigiLocker + VAHAN simulated match (98%) verified ${cleanPlate} for ${newSubmission.applicantName}`
        : `Submitted Identity (${societyForm.idType} ••••${newSubmission.idLast4}) & Vehicle (${cleanPlate}) to Society Manager Queue`
    );

    showToast(
      isInstant
        ? "Verified! DigiLocker + VAHAN match passed. Society gate QR unlocked."
        : "Submitted! Your identity & vehicle details are pending Society Manager review."
    );
  }, [societyForm, appendAudit, showToast]);

  const handleSocietyManagerDecision = useCallback(
    (
      submission: SocietySubmission,
      decision: "VERIFIED" | "ACTION_REQUIRED" | "REJECTED"
    ) => {
      // Fail-closed RBAC: only ADMIN (demo Society Manager) may decide.
      // Production must enforce JWT + server-side role middleware on this endpoint.
      if (!currentUser || currentUser.role !== "ADMIN") {
        showToast(
          "Unauthorized: Society Manager / Admin role required.",
          "error"
        );
        appendAudit(
          "RBAC_DENIED",
          submission?.id || "unknown",
          `Non-admin attempted society ${decision} (actor=${
            currentUser?.id || "null"
          })`
        );
        return;
      }

      const allChecked =
        managerChecklist.idMatchesName &&
        managerChecklist.photoLegible &&
        managerChecklist.plateMatchesRc &&
        managerChecklist.vehicleGenuine;

      if (decision === "VERIFIED" && !allChecked) {
        showToast(
          "Complete all 4 mandatory verification checklist items before approving.",
          "error"
        );
        return;
      }

      setSocietySubmissions((prev) =>
        prev.map((s) =>
          s.id === submission.id ? { ...s, status: decision } : s
        )
      );

      if (submission.isCurrentUser) {
        setSocietyVerifStatus(decision);
        if (decision === "ACTION_REQUIRED") {
          setSocietyFlaggedReasons([
            selectedActionReason,
            ...(managerDecisionNote.trim()
              ? [managerDecisionNote.trim()]
              : []),
          ]);
        } else {
          setSocietyFlaggedReasons([]);
        }
      }

      appendAudit(
        `SOCIETY_ENTRY_${decision}`,
        submission.id,
        `Society Manager marked ${submission.applicantName} (${submission.regNumber}) as ${decision}${
          decision === "VERIFIED"
            ? " · 7-day raw document purge scheduled"
            : ""
        }`
      );

      setManagerChecklist({
        idMatchesName: false,
        photoLegible: false,
        plateMatchesRc: false,
        vehicleGenuine: false,
      });
      setManagerDecisionNote("");

      showToast(
        decision === "VERIFIED"
          ? `${submission.applicantName} verified! Gate QR unlocked & 7-day doc purge scheduled.`
          : decision === "ACTION_REQUIRED"
          ? `Sent Action Required (${selectedActionReason}) notification to ${submission.applicantName}.`
          : `Submission rejected and logged to DPDP audit trail.`,
        decision === "VERIFIED" ? "success" : "error"
      );
    },
    [
      currentUser,
      managerChecklist,
      selectedActionReason,
      managerDecisionNote,
      appendAudit,
      showToast,
    ]
  );

  return {
    societyStep,
    setSocietyStep,
    societyVerifStatus,
    setSocietyVerifStatus,
    societyConsentChecked,
    setSocietyConsentChecked,
    showPrivacyDrawer,
    setShowPrivacyDrawer,
    societyForm,
    setSocietyForm,
    societyErrors,
    setSocietyErrors,
    societyFlaggedReasons,
    societySubmissions,
    selectedSocietyReviewId,
    setSelectedSocietyReviewId,
    managerChecklist,
    setManagerChecklist,
    managerDecisionNote,
    setManagerDecisionNote,
    selectedActionReason,
    setSelectedActionReason,
    validateSocietyIdentityStep,
    validateSocietyVehicleStep,
    handleSocietyFileAttach,
    handleSubmitSocietyVerification,
    handleSocietyManagerDecision,
  };
}

// --- src/components/ParkVoltLogo.tsx ---

interface ParkVoltLogoProps {
  light?: boolean;
}

const ParkVoltLogo = React.memo(function ParkVoltLogo({
  light = false,
}: ParkVoltLogoProps) {
  return (
    <div className="flex items-center gap-2.5 select-none">
      <div
        className={`w-8 h-8 rounded-full flex items-center justify-center shrink-0 ${
          light ? "bg-[#E9EFE6] text-[#19382F]" : "bg-[#19382F] text-[#E6BC73]"
        }`}
      >
        <div className="relative flex items-center justify-center">
          <MapPin className="w-5 h-5 stroke-[2.2]" />
          <Zap className="w-2.5 h-2.5 absolute -mt-0.5 fill-current" />
        </div>
      </div>
      <span
        className={`text-lg font-extrabold tracking-tight ${
          light ? "text-white" : "text-[#292D2A]"
        }`}
      >
        ParkVolt
      </span>
    </div>
  );
});

// --- src/components/Badge.tsx ---

type BadgeVariant =
  | "default"
  | "success"
  | "warning"
  | "error"
  | "info"
  | "gold";

interface BadgeProps {
  children: React.ReactNode;
  variant?: BadgeVariant;
}

const BADGE_STYLES: Record<BadgeVariant, string> = {
  default: "bg-[#E9EFE6] text-[#244B3C] border-[#A8B7A0]/50",
  success: "bg-[#E9EFE6] text-[#347A55] border-[#347A55]/30",
  warning: "bg-[#FDF3E3] text-[#B77932] border-[#C77B45]/30",
  error: "bg-[#FBECEB] text-[#B84A43] border-[#B84A43]/30",
  info: "bg-[#EBF2F7] text-[#47759B] border-[#47759B]/30",
  gold: "bg-[#E6BC73] text-[#19382F] border-[#E6BC73]",
};

const Badge = React.memo(function Badge({
  children,
  variant = "default",
}: BadgeProps) {
  return (
    <span
      className={`inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-bold border ${
        BADGE_STYLES[variant] || BADGE_STYLES.default
      }`}
    >
      {children}
    </span>
  );
});

// --- src/components/LightPuneMap.tsx ---

interface LightPuneMapProps {
  properties: Property[];
  selectedId: string;
  onSelect: (id: string) => void;
  onViewDetails: (prop: Property) => void;
  heightClass?: string;
  tooltipStyle?: "bottom" | "floating";
}

const LightPuneMap = React.memo(function LightPuneMap({
  properties,
  selectedId,
  onSelect,
  onViewDetails,
  heightClass = "h-80",
  tooltipStyle = "bottom",
}: LightPuneMapProps) {
  const activeProp =
    properties.find((p) => p.id === selectedId) || properties[0];

  return (
    <div
      className={`relative w-full ${heightClass} rounded-[16px] overflow-hidden border border-[#E5E0D7] bg-[#EFECE3] select-none shadow-sm`}
    >
      <svg
        className="absolute inset-0 w-full h-full"
        viewBox="0 0 400 320"
        preserveAspectRatio="none"
      >
        <rect width="400" height="320" fill="#EFECE3" />
        <path d="M0,20 Q60,10 90,70 T30,140 L0,140 Z" fill="#DDE5D5" />
        <path d="M270,180 Q330,160 390,220 L400,320 L260,320 Z" fill="#DDE5D5" />
        <ellipse cx="215" cy="95" rx="45" ry="26" fill="#E2E8DA" />
        <path
          d="M0,250 Q120,210 210,235 T400,190"
          fill="none"
          stroke="#C8DCE6"
          strokeWidth="12"
        />
        <path
          d="M0,90 L400,115 M0,180 L400,160 M110,0 L140,320 M250,0 L230,320 M330,0 L355,320"
          stroke="#FFFDF9"
          strokeWidth="6"
        />
        <path
          d="M40,0 L80,320 M0,45 L400,55 M0,275 L400,260"
          stroke="#FFFDF9"
          strokeWidth="3"
        />
        <text
          x="175"
          y="150"
          fill="#8E948C"
          fontSize="13"
          fontWeight="700"
          letterSpacing="3"
        >
          PUNE
        </text>
      </svg>

      <div className="absolute top-3 left-3 z-20 px-2.5 py-1 rounded-full bg-[#FFFDF9]/90 border border-[#E5E0D7] text-[10px] font-bold text-[#6F756F]">
        Interactive Demo Map · Pune Pilot
      </div>

      {properties.map((p) => {
        const isSelected = activeProp?.id === p.id;
        return (
          <button
            key={p.id}
            onClick={() => onSelect(p.id)}
            style={{ left: `${p.mapX}%`, top: `${p.mapY}%` }}
            className={`absolute -translate-x-1/2 -translate-y-full z-20 transition-transform ${
              isSelected ? "scale-125 z-30" : "hover:scale-110"
            }`}
            title={p.name}
          >
            <div
              className={`w-8 h-8 rounded-full rounded-br-none rotate-45 flex items-center justify-center shadow-md border-2 ${
                isSelected
                  ? "bg-[#1C8C5A] border-white text-white"
                  : "bg-[#244B3C] border-white text-[#E9EFE6]"
              }`}
            >
              <Zap className="w-3.5 h-3.5 -rotate-45 fill-current" />
            </div>
          </button>
        );
      })}

      {activeProp && tooltipStyle === "floating" && (
        <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-[#FFFDF9] px-4 py-3 rounded-[14px] border border-[#E5E0D7] shadow-lg flex items-center justify-between gap-3 z-30 min-w-[215px] max-w-[92%]">
          <div className="min-w-0">
            <p className="text-xs font-extrabold text-[#292D2A] truncate">
              {activeProp.name}
            </p>
            <p className="text-[11px] text-[#6F756F] flex items-center gap-1 mt-0.5">
              <Star className="w-3 h-3 text-[#C77B45] fill-current" />
              <span className="font-bold text-[#292D2A]">
                {activeProp.rating}
              </span>
              <span>· {activeProp.distanceKm} km</span>
            </p>
          </div>
          <button
            onClick={() => onViewDetails(activeProp)}
            className="px-2.5 py-1.5 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-[11px] font-semibold shrink-0 transition"
          >
            View
          </button>
        </div>
      )}

      {activeProp && tooltipStyle === "bottom" && (
        <div className="absolute bottom-3 left-3 right-3 bg-[#FFFDF9] p-3 rounded-[14px] border border-[#E5E0D7] shadow-lg flex items-center gap-3 z-30">
          <img
            src={activeProp.image}
            alt={activeProp.name}
            className="w-16 h-14 rounded-[10px] object-cover shrink-0"
          />
          <div className="flex-1 min-w-0">
            <p className="text-xs font-extrabold text-[#292D2A] truncate">
              {activeProp.name}
            </p>
            <p className="text-[11px] text-[#6F756F] flex items-center gap-1.5 mt-0.5">
              <Star className="w-3 h-3 text-[#C77B45] fill-current" />
              <span className="font-bold text-[#292D2A]">
                {activeProp.rating}
              </span>
              <span>({activeProp.reviewCount})</span>
              <span>· {activeProp.distanceKm} km</span>
            </p>
            <p className="text-xs font-bold text-[#244B3C] mt-0.5">
              ₹{activeProp.baseHourlyRate}/hr
              {activeProp.hasCharging
                ? ` · ₹${activeProp.ratePerKwh}/kWh`
                : " · Parking Only"}
            </p>
          </div>
          <button
            onClick={() => onViewDetails(activeProp)}
            className="px-3 py-2 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-bold shrink-0 transition"
          >
            View Details
          </button>
        </div>
      )}
    </div>
  );
});

// --- src/components/NavHistoryControls.tsx ---

interface NavHistoryControlsProps {
  variant?: "light" | "dark";
  showBreadcrumb?: boolean;
  canGoBack: boolean;
  canGoForward: boolean;
  goBack: () => void;
  goForward: () => void;
  currentLabel: string;
}

const NavHistoryControls = React.memo(function NavHistoryControls({
  variant = "light",
  showBreadcrumb = false,
  canGoBack,
  canGoForward,
  goBack,
  goForward,
  currentLabel,
}: NavHistoryControlsProps) {
  const btnBase =
    variant === "dark"
      ? "bg-white/10 text-white hover:bg-white/20 disabled:opacity-35"
      : "bg-[#FFFDF9] text-[#292D2A] border border-[#E5E0D7] hover:bg-[#E9EFE6] disabled:opacity-35";

  return (
    <div className="flex items-center gap-2">
      <div className="flex items-center gap-1">
        <button
          onClick={goBack}
          disabled={!canGoBack}
          title="Go Back (Alt + ←)"
          aria-label="Go Back"
          className={`w-8 h-8 rounded-[8px] flex items-center justify-center transition ${btnBase}`}
        >
          <ArrowLeft className="w-4 h-4" />
        </button>
        <button
          onClick={goForward}
          disabled={!canGoForward}
          title="Go Forward (Alt + →)"
          aria-label="Go Forward"
          className={`w-8 h-8 rounded-[8px] flex items-center justify-center transition ${btnBase}`}
        >
          <ArrowRight className="w-4 h-4" />
        </button>
      </div>
      {showBreadcrumb && (
        <span className="px-3 py-1 rounded-full bg-[#E9EFE6] text-[#244B3C] text-xs font-bold truncate max-w-[260px]">
          {currentLabel || "ParkVolt"}
        </span>
      )}
    </div>
  );
});

// --- src/components/DashboardSidebar.tsx ---

interface SidebarItem {
  id: string;
  label: string;
  icon: React.ComponentType<{ className?: string }>;
  isActive: boolean;
  badge?: string | number | null;
  action: () => void;
}

interface DashboardSidebarProps {
  isMobileDrawer?: boolean;
  activeView: AppView;
  customerTab: CustomerTab;
  hostTab: HostTab;
  adminTab: AdminTab;
  activeBookingId: string;
  societyVerifStatus: SocietyVerificationStatus;
  pendingSocietyCount: number;
  navigateTo: (entry: HistoryEntry) => void;
  onDemoLogin: (role: UserRole) => void;
  onLogout: () => void;
  onCloseMobile: () => void;
}

const DashboardSidebar = React.memo(function DashboardSidebar({
  isMobileDrawer = false,
  activeView,
  customerTab,
  hostTab,
  adminTab,
  activeBookingId,
  societyVerifStatus,
  pendingSocietyCount,
  navigateTo,
  onDemoLogin,
  onLogout,
  onCloseMobile,
}: DashboardSidebarProps) {
  const role: UserRole =
    activeView === "HOST_PORTAL"
      ? "HOST"
      : activeView === "ADMIN_CONSOLE"
      ? "ADMIN"
      : "CUSTOMER";

  const items: SidebarItem[] = useMemo(() => {
    if (role === "CUSTOMER") {
      return [
        {
          id: "DASHBOARD",
          label: "Dashboard",
          icon: LayoutDashboard,
          isActive:
            activeView === "CUSTOMER_DASHBOARD" && customerTab === "DASHBOARD",
          action: () =>
            navigateTo({
              page: "CUSTOMER_DASHBOARD",
              tab: "DASHBOARD",
              label: "Dashboard",
            }),
        },
        {
          id: "FIND_PARKING",
          label: "Find Parking",
          icon: Car,
          isActive:
            activeView === "FIND_PARKING" || activeView === "CHECKOUT",
          action: () =>
            navigateTo({ page: "FIND_PARKING", label: "Find Parking" }),
        },
        {
          id: "FIND_CHARGING",
          label: "Find Charging",
          icon: Zap,
          isActive: activeView === "FIND_CHARGING",
          action: () =>
            navigateTo({
              page: "FIND_CHARGING",
              label: "Find Charging Point",
            }),
        },
        {
          id: "BOOKINGS",
          label: "My Bookings",
          icon: Calendar,
          isActive:
            activeView === "CUSTOMER_DASHBOARD" && customerTab === "BOOKINGS",
          action: () =>
            navigateTo({
              page: "CUSTOMER_DASHBOARD",
              tab: "BOOKINGS",
              label: "My Bookings",
            }),
        },
        {
          id: "VEHICLES",
          label: "My Vehicles",
          icon: Car,
          isActive:
            activeView === "CUSTOMER_DASHBOARD" && customerTab === "VEHICLES",
          action: () =>
            navigateTo({
              page: "CUSTOMER_DASHBOARD",
              tab: "VEHICLES",
              label: "My Vehicles",
            }),
        },
        {
          id: "QR",
          label: "QR & Charging",
          icon: QrCode,
          isActive: activeView === "QR_SESSION",
          action: () =>
            navigateTo({
              page: "QR_SESSION",
              bookingId: activeBookingId,
              label: "QR & Charging",
            }),
        },
        {
          id: "SOCIETY_VERIFY",
          label: "Society Verify",
          icon: UserCheck,
          isActive: activeView === "SOCIETY_VERIFICATION",
          badge:
            societyVerifStatus === "VERIFIED"
              ? "✓"
              : societyVerifStatus === "PENDING_REVIEW"
              ? "⏳"
              : societyVerifStatus === "ACTION_REQUIRED"
              ? "!"
              : null,
          action: () =>
            navigateTo({
              page: "SOCIETY_VERIFICATION",
              label: "Society Entry Verification",
            }),
        },
        {
          id: "REVIEWS",
          label: "Reviews",
          icon: Star,
          isActive:
            activeView === "CUSTOMER_DASHBOARD" && customerTab === "REVIEWS",
          action: () =>
            navigateTo({
              page: "CUSTOMER_DASHBOARD",
              tab: "REVIEWS",
              label: "Reviews",
            }),
        },
        {
          id: "SUPPORT",
          label: "Support",
          icon: HelpCircle,
          isActive:
            activeView === "CUSTOMER_DASHBOARD" && customerTab === "SUPPORT",
          action: () =>
            navigateTo({
              page: "CUSTOMER_DASHBOARD",
              tab: "SUPPORT",
              label: "Support",
            }),
        },
        {
          id: "SETTINGS",
          label: "Settings",
          icon: Settings,
          isActive:
            activeView === "CUSTOMER_DASHBOARD" && customerTab === "SETTINGS",
          action: () =>
            navigateTo({
              page: "CUSTOMER_DASHBOARD",
              tab: "SETTINGS",
              label: "Settings",
            }),
        },
      ];
    }

    if (role === "HOST") {
      return [
        {
          id: "DASHBOARD",
          label: "Dashboard",
          icon: LayoutDashboard,
          isActive: activeView === "HOST_PORTAL" && hostTab === "DASHBOARD",
          action: () =>
            navigateTo({
              page: "HOST_PORTAL",
              tab: "DASHBOARD",
              label: "Host Dashboard",
            }),
        },
        {
          id: "ONBOARD",
          label: "Properties & AI",
          icon: Building2,
          isActive: activeView === "HOST_PORTAL" && hostTab === "ONBOARD",
          action: () =>
            navigateTo({
              page: "HOST_PORTAL",
              tab: "ONBOARD",
              label: "Host · Properties & AI",
            }),
        },
        {
          id: "PRICING",
          label: "AI Pricing & Hours",
          icon: Sparkles,
          isActive: activeView === "HOST_PORTAL" && hostTab === "PRICING",
          action: () =>
            navigateTo({
              page: "HOST_PORTAL",
              tab: "PRICING",
              label: "Host · AI Pricing",
            }),
        },
        {
          id: "DISCOVERY",
          label: "Live Map Preview",
          icon: MapPin,
          isActive: activeView === "FIND_PARKING",
          action: () =>
            navigateTo({ page: "FIND_PARKING", label: "Find Parking" }),
        },
      ];
    }

    return [
      {
        id: "DASHBOARD",
        label: "Overview",
        icon: LayoutDashboard,
        isActive: activeView === "ADMIN_CONSOLE" && adminTab === "DASHBOARD",
        action: () =>
          navigateTo({
            page: "ADMIN_CONSOLE",
            tab: "DASHBOARD",
            label: "Admin Overview",
          }),
      },
      {
        id: "VERIFICATIONS",
        label: "Host Verifications",
        icon: ShieldCheck,
        isActive: activeView === "ADMIN_CONSOLE" && adminTab === "VERIFICATIONS",
        action: () =>
          navigateTo({
            page: "ADMIN_CONSOLE",
            tab: "VERIFICATIONS",
            label: "Admin · Verifications",
          }),
      },
      {
        id: "SOCIETY_QUEUE",
        label: "Society Entry Queue",
        icon: UserCheck,
        isActive:
          activeView === "ADMIN_CONSOLE" && adminTab === "SOCIETY_QUEUE",
        badge: pendingSocietyCount || null,
        action: () =>
          navigateTo({
            page: "ADMIN_CONSOLE",
            tab: "SOCIETY_QUEUE",
            label: "Admin · Society Entry Queue",
          }),
      },
      {
        id: "AUDIT",
        label: "DPDP Audit Logs",
        icon: Lock,
        isActive: activeView === "ADMIN_CONSOLE" && adminTab === "AUDIT",
        action: () =>
          navigateTo({
            page: "ADMIN_CONSOLE",
            tab: "AUDIT",
            label: "Admin · DPDP Audit",
          }),
      },
      {
        id: "DISCOVERY",
        label: "Live Marketplace",
        icon: Search,
        isActive: activeView === "FIND_PARKING",
        action: () =>
          navigateTo({ page: "FIND_PARKING", label: "Find Parking" }),
      },
    ];
  }, [
    role,
    activeView,
    customerTab,
    hostTab,
    adminTab,
    activeBookingId,
    societyVerifStatus,
    pendingSocietyCount,
    navigateTo,
  ]);

  return (
    <aside
      className={`${
        isMobileDrawer ? "flex w-64 h-full" : "hidden md:flex w-60 min-h-screen"
      } flex-col bg-gradient-to-b from-[#0E2A21] via-[#133329] to-[#19382F] text-white shrink-0`}
    >
      <div className="h-16 px-5 flex items-center justify-between border-b border-white/10">
        <button
          onClick={() => {
            navigateTo({ page: "LANDING", label: "Home" });
            onCloseMobile();
          }}
        >
          <ParkVoltLogo light />
        </button>
        {isMobileDrawer && (
          <button
            onClick={onCloseMobile}
            className="p-1 text-white/75 hover:text-white"
          >
            <X className="w-5 h-5" />
          </button>
        )}
      </div>

      <nav className="flex-1 px-3 py-4 space-y-1.5 overflow-y-auto">
        {items.map((item) => (
          <button
            key={item.id}
            onClick={() => {
              item.action();
              onCloseMobile();
            }}
            className={`w-full flex items-center gap-3 px-4 py-2.5 rounded-[10px] text-sm font-semibold transition ${
              item.isActive
                ? "bg-[#1C6B4B] text-white shadow-sm"
                : "text-white/80 hover:text-white hover:bg-white/10"
            }`}
          >
            <item.icon className="w-4 h-4 shrink-0" />
            <span className="flex-1 text-left">{item.label}</span>
            {item.badge && (
              <span className="px-1.5 py-0.5 rounded-full bg-[#E6BC73] text-[#19382F] text-[10px] font-extrabold leading-none">
                {item.badge}
              </span>
            )}
          </button>
        ))}
      </nav>

      <div className="p-3.5 border-t border-white/10 space-y-2.5">
        <div className="bg-black/20 p-2 rounded-[10px] space-y-1.5">
          <p className="text-[10px] uppercase tracking-wider font-bold text-[#A8B7A0] px-1">
            Switch Demo Portal
          </p>
          <div className="grid grid-cols-3 gap-1">
            {(["CUSTOMER", "HOST", "ADMIN"] as UserRole[]).map((r) => (
              <button
                key={r}
                onClick={() => {
                  onDemoLogin(r);
                  onCloseMobile();
                }}
                className={`py-1 rounded-[6px] text-[11px] font-bold transition ${
                  role === r
                    ? "bg-[#E6BC73] text-[#19382F]"
                    : "text-white/70 hover:bg-white/10"
                }`}
              >
                {r === "CUSTOMER" ? "Driver" : r === "HOST" ? "Host" : "Admin"}
              </button>
            ))}
          </div>
        </div>

        <button
          onClick={() => {
            onLogout();
            onCloseMobile();
          }}
          className="w-full flex items-center gap-3 px-4 py-2.5 rounded-[10px] text-sm font-semibold text-white/80 hover:text-white hover:bg-white/10 transition"
        >
          <LogOut className="w-4 h-4 shrink-0" /> Logout
        </button>
      </div>
    </aside>
  );
});

// --- src/components/OcppChargingCard.tsx ---

interface OcppChargingCardProps {
  booking: Booking;
  onStartCharging: (booking: Booking) => void;
  onStopCharging: (booking: Booking, deliveredKwh: number) => void;
  onRequireGateScan: () => void;
}

/**
 * Isolated Simulated OCPP 1.6J Telemetry Card.
 * Keeps the 3-second telemetry interval state local so ticking kWh/SoC updates
 * do not re-render the surrounding App shell, sidebar, or QR pass card.
 */
const OcppChargingCard = React.memo(function OcppChargingCard({
  booking,
  onStartCharging,
  onStopCharging,
  onRequireGateScan,
}: OcppChargingCardProps) {
  const [ocppRunning, setOcppRunning] = useState(false);
  const [ocppSeconds, setOcppSeconds] = useState(0);
  const [ocppKwh, setOcppKwh] = useState(0);

  useEffect(() => {
    if (!ocppRunning) return;
    const id = setInterval(() => {
      setOcppSeconds((s) => s + 3);
      setOcppKwh((k) => Number((k + 0.42).toFixed(2)));
    }, 3000);
    return () => clearInterval(id);
  }, [ocppRunning]);

  const handleToggleOcpp = () => {
    if (!ocppRunning) {
      if (booking.status === "CONFIRMED") {
        onRequireGateScan();
        return;
      }
      setOcppRunning(true);
      onStartCharging(booking);
    } else {
      setOcppRunning(false);
      onStopCharging(booking, ocppKwh);
    }
  };

  return (
    <div className="bg-[#FFFDF9] p-6 rounded-[18px] border border-[#E5E0D7] shadow-sm flex flex-col justify-between space-y-5">
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-lg font-extrabold text-[#292D2A]">
            Charging in Progress
          </h2>
          <p className="text-xs text-[#6F756F]">
            {booking.connector} · {booking.vehicleLabel}
          </p>
        </div>
        <Badge variant="warning">SIMULATED OCPP 1.6J</Badge>
      </div>

      <div className="flex items-center justify-around gap-4 py-2">
        <div className="relative w-32 h-32 flex items-center justify-center">
          <svg className="w-32 h-32 -rotate-90" viewBox="0 0 120 120">
            <circle
              cx="60"
              cy="60"
              r="50"
              fill="none"
              stroke="#E9EFE6"
              strokeWidth="12"
            />
            <circle
              cx="60"
              cy="60"
              r="50"
              fill="none"
              stroke="#1C8C5A"
              strokeWidth="12"
              strokeLinecap="round"
              strokeDasharray="314"
              strokeDashoffset={
                314 - Math.min(1, (48 + ocppKwh * 4) / 100) * 314
              }
            />
          </svg>
          <div className="absolute text-center">
            <span className="text-2xl font-extrabold text-[#292D2A]">
              {Math.min(100, Math.round(48 + ocppKwh * 4))}%
            </span>
            <p className="text-[10px] font-bold text-[#6F756F]">Est. SoC</p>
          </div>
        </div>

        <div className="space-y-3">
          <div>
            <p className="text-xs text-[#6F756F]">Energy Consumed</p>
            <p className="text-xl font-extrabold text-[#292D2A]">
              {ocppKwh.toFixed(2)}{" "}
              <span className="text-xs font-semibold">kWh</span>
            </p>
          </div>
          <div>
            <p className="text-xs text-[#6F756F]">Estimated Cost</p>
            <p className="text-xl font-extrabold text-[#244B3C]">
              ₹{Math.round(ocppKwh * 12)}
            </p>
          </div>
        </div>
      </div>

      <div className="p-3.5 rounded-[12px] bg-[#E9EFE6] flex items-center justify-between">
        <div className="flex items-center gap-2.5 text-[#244B3C]">
          <BatteryCharging className="w-5 h-5" />
          <div>
            <p className="text-[11px] font-semibold">Session Time</p>
            <p className="text-lg font-extrabold font-mono">
              00:{String(Math.floor(ocppSeconds / 60)).padStart(2, "0")}:
              {String(ocppSeconds % 60).padStart(2, "0")}
            </p>
          </div>
        </div>
        <span className="text-xs font-bold text-[#347A55]">
          {ocppRunning ? "● Streaming" : "Standby"}
        </span>
      </div>

      <button
        onClick={handleToggleOcpp}
        className={`w-full py-3 rounded-[10px] text-sm font-extrabold transition ${
          ocppRunning
            ? "bg-[#F6F2E9] border-2 border-[#244B3C] text-[#244B3C] hover:bg-[#E9EFE6]"
            : "bg-[#244B3C] hover:bg-[#19382F] text-white"
        }`}
      >
        {ocppRunning ? "End Charging Session" : "Start Simulated Charging"}
      </button>
    </div>
  );
});

// --- src/components/modals/AuthModal.tsx ---

interface AuthModalProps {
  open: boolean;
  authMode: "LOGIN" | "REGISTER";
  setAuthMode: (mode: "LOGIN" | "REGISTER") => void;
  showPassword: boolean;
  setShowPassword: React.Dispatch<React.SetStateAction<boolean>>;
  dpdpConsent: boolean;
  setDpdpConsent: (checked: boolean) => void;
  onClose: () => void;
  onDemoLogin: (role: UserRole) => void;
  onRegisterSuccess: () => void;
}

const AuthModal = React.memo(function AuthModal({
  open,
  authMode,
  setAuthMode,
  showPassword,
  setShowPassword,
  dpdpConsent,
  setDpdpConsent,
  onClose,
  onDemoLogin,
  onRegisterSuccess,
}: AuthModalProps) {
  if (!open) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
      <div className="bg-[#FFFDF9] rounded-[20px] border border-[#E5E0D7] shadow-2xl max-w-3xl w-full overflow-hidden grid md:grid-cols-2 relative">
        <button
          onClick={onClose}
          className="absolute top-3.5 right-3.5 z-20 w-8 h-8 rounded-full bg-black/25 hover:bg-black/40 text-white flex items-center justify-center"
          aria-label="Close auth modal"
        >
          <X className="w-4 h-4" />
        </button>

        <div className="p-6 sm:p-8 space-y-5">
          <ParkVoltLogo />
          <div>
            <h2 className="text-xl font-extrabold text-[#292D2A]">
              {authMode === "LOGIN" ? "Welcome Back" : "Create Account"}
            </h2>
            <p className="text-xs text-[#6F756F] mt-0.5">
              {authMode === "LOGIN"
                ? "Sign in to access guaranteed Pune parking & EV charging."
                : "Register with DPDP consent, then complete Society Entry Verification."}
            </p>
          </div>

          <form
            onSubmit={(e) => {
              e.preventDefault();
              if (authMode === "REGISTER") {
                onRegisterSuccess();
              } else {
                onDemoLogin("CUSTOMER");
              }
            }}
            className="space-y-3 text-xs"
          >
            <input
              type="email"
              required
              defaultValue="aarav.mehta@pune-ev.in"
              placeholder="Email Address"
              className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
            />
            <div className="relative">
              <input
                type={showPassword ? "text" : "password"}
                required
                defaultValue="ParkVolt@2026"
                placeholder="Password"
                className="w-full p-2.5 pr-9 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
              />
              <button
                type="button"
                onClick={() => setShowPassword((v) => !v)}
                className="absolute right-2.5 top-2.5 text-[#6F756F]"
              >
                {showPassword ? (
                  <EyeOff className="w-4 h-4" />
                ) : (
                  <Eye className="w-4 h-4" />
                )}
              </button>
            </div>

            {authMode === "REGISTER" && (
              <label className="flex items-start gap-2 text-[11px] text-[#6F756F] cursor-pointer">
                <input
                  type="checkbox"
                  required
                  checked={dpdpConsent}
                  onChange={(e) => setDpdpConsent(e.target.checked)}
                  className="mt-0.5 accent-[#244B3C]"
                />
                <span>
                  I agree to essential DPDP data processing for reservations and
                  encrypted vehicle plates.
                </span>
              </label>
            )}

            <button
              type="submit"
              className="w-full py-2.5 rounded-[8px] bg-[#19382F] hover:bg-[#244B3C] text-white font-extrabold transition"
            >
              {authMode === "LOGIN" ? "Sign In" : "Create Account & Verify"}
            </button>
          </form>

          <div className="pt-3 border-t border-[#E5E0D7] space-y-2">
            <p className="text-[11px] font-bold text-[#6F756F] text-center">
              Instant 1-Click Demo Portals
            </p>
            <div className="grid grid-cols-3 gap-2">
              <button
                onClick={() => onDemoLogin("CUSTOMER")}
                className="py-1.5 rounded-[8px] bg-[#E9EFE6] text-[#244B3C] text-[11px] font-bold hover:bg-[#244B3C] hover:text-white transition"
              >
                EV Driver
              </button>
              <button
                onClick={() => onDemoLogin("HOST")}
                className="py-1.5 rounded-[8px] bg-[#E9EFE6] text-[#244B3C] text-[11px] font-bold hover:bg-[#244B3C] hover:text-white transition"
              >
                Host Portal
              </button>
              <button
                onClick={() => onDemoLogin("ADMIN")}
                className="py-1.5 rounded-[8px] bg-[#E9EFE6] text-[#244B3C] text-[11px] font-bold hover:bg-[#244B3C] hover:text-white transition"
              >
                Admin
              </button>
            </div>
            <p className="text-[11px] text-center text-[#6F756F] pt-1">
              {authMode === "LOGIN"
                ? "New to ParkVolt?"
                : "Already have an account?"}{" "}
              <button
                onClick={() =>
                  setAuthMode(authMode === "LOGIN" ? "REGISTER" : "LOGIN")
                }
                className="font-bold text-[#244B3C] hover:underline"
              >
                {authMode === "LOGIN" ? "Sign Up" : "Login"}
              </button>
            </p>
          </div>
        </div>

        <div className="hidden md:block relative bg-[#19382F]">
          <img
            src="https://images.unsplash.com/photo-1593941707882-a5bba14938c7?auto=format&fit=crop&w=900&q=80"
            alt="Drive Smart Live Green"
            className="w-full h-full object-cover opacity-80"
          />
          <div className="absolute inset-0 bg-gradient-to-t from-[#0E261E] via-transparent to-[#0E261E]/60" />
          <div className="absolute top-8 right-7 text-right text-white">
            <p className="font-editorial italic text-3xl leading-tight">
              Drive Smart.
              <br />
              Live Green.
            </p>
          </div>
        </div>
      </div>
    </div>
  );
});

// --- src/components/modals/StayPreviewModal.tsx ---

interface StayPreviewModalProps {
  open: boolean;
  onClose: () => void;
  onInspectBaner: () => void;
}

const StayPreviewModal = React.memo(function StayPreviewModal({
  open,
  onClose,
  onInspectBaner,
}: StayPreviewModalProps) {
  if (!open) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
      <div className="bg-[#FFFDF9] rounded-[20px] border border-[#E5E0D7] max-w-lg w-full p-6 space-y-4">
        <div className="flex items-center justify-between">
          <Badge variant="gold">Stay + Park + Charge · Phase 3 Architecture</Badge>
          <button
            onClick={onClose}
            className="p-1 text-[#6F756F] hover:text-[#292D2A]"
          >
            <X className="w-5 h-5" />
          </button>
        </div>
        <h3 className="font-editorial text-2xl text-[#292D2A]">
          One Unified Hospitality &amp; EV Booking
        </h3>
        <p className="text-xs text-[#6F756F] leading-relaxed">
          Reserve a boutique hotel room, a guaranteed basement parking bay, and
          overnight Type 2 AC charging under one atomic reservation ID and one
          signed QR pass. Built on our multi-item{" "}
          <code className="font-mono text-[#244B3C]">booking_items</code>{" "}
          schema.
        </p>
        <div className="p-3.5 rounded-[12px] bg-[#E9EFE6] text-xs text-[#244B3C] font-semibold">
          Participating Pune Pilot Preview Hotels: Baner Executive Suites &amp;
          Koregaon Park Boutique Courtyard.
        </div>
        <div className="flex justify-end gap-2">
          <button
            onClick={onClose}
            className="px-4 py-2 rounded-[8px] border border-[#E5E0D7] text-xs font-bold"
          >
            Close
          </button>
          <button
            onClick={onInspectBaner}
            className="px-4 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
          >
            Inspect Baner Suites →
          </button>
        </div>
      </div>
    </div>
  );
});

// --- src/components/modals/AddVehicleModal.tsx ---

interface AddVehicleModalProps {
  open: boolean;
  newVehicleSpecId: string;
  setNewVehicleSpecId: (id: string) => void;
  newVehiclePlate: string;
  setNewVehiclePlate: (plate: string) => void;
  onClose: () => void;
  onSave: () => void;
}

const AddVehicleModal = React.memo(function AddVehicleModal({
  open,
  newVehicleSpecId,
  setNewVehicleSpecId,
  newVehiclePlate,
  setNewVehiclePlate,
  onClose,
  onSave,
}: AddVehicleModalProps) {
  if (!open) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
      <div className="bg-[#FFFDF9] rounded-[18px] border border-[#E5E0D7] max-w-md w-full p-6 space-y-4 text-xs">
        <div className="flex items-center justify-between">
          <h3 className="text-base font-extrabold text-[#292D2A]">
            Add EV to Your Garage
          </h3>
          <button onClick={onClose}>
            <X className="w-4 h-4 text-[#6F756F]" />
          </button>
        </div>
        <div>
          <label className="font-bold block mb-1">Select Indian EV Model</label>
          <select
            value={newVehicleSpecId}
            onChange={(e) => setNewVehicleSpecId(e.target.value)}
            className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7] font-semibold"
          >
            {INDIAN_EV_CATALOG.map((ev) => (
              <option key={ev.id} value={ev.id}>
                {ev.make} {ev.model} ({ev.connectors.join(" / ")})
              </option>
            ))}
          </select>
        </div>
        <div>
          <label className="font-bold block mb-1">
            Registration Plate (Encrypted AES-256-GCM)
          </label>
          <input
            type="text"
            value={newVehiclePlate}
            onChange={(e) => setNewVehiclePlate(e.target.value.toUpperCase())}
            placeholder="e.g., MH14EV9021"
            className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7] font-mono"
          />
        </div>
        <div className="flex justify-end gap-2 pt-2">
          <button
            onClick={onClose}
            className="px-4 py-2 rounded-[8px] border border-[#E5E0D7] font-bold"
          >
            Cancel
          </button>
          <button
            onClick={onSave}
            className="px-4 py-2 rounded-[8px] bg-[#244B3C] text-white font-bold"
          >
            Save Vehicle
          </button>
        </div>
      </div>
    </div>
  );
});

// --- src/components/modals/ReviewModal.tsx ---

interface ReviewModalProps {
  booking: Booking | null;
  reviewRating: number;
  setReviewRating: (rating: number) => void;
  reviewText: string;
  setReviewText: (text: string) => void;
  onClose: () => void;
  onSubmit: () => void;
}

const ReviewModal = React.memo(function ReviewModal({
  booking,
  reviewRating,
  setReviewRating,
  reviewText,
  setReviewText,
  onClose,
  onSubmit,
}: ReviewModalProps) {
  if (!booking) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
      <div className="bg-[#FFFDF9] rounded-[18px] border border-[#E5E0D7] max-w-md w-full p-6 space-y-4 text-xs">
        <div className="flex items-center justify-between">
          <h3 className="text-base font-extrabold text-[#292D2A]">
            Rate {booking.propertyName}
          </h3>
          <button onClick={onClose}>
            <X className="w-4 h-4 text-[#6F756F]" />
          </button>
        </div>
        <div className="flex items-center gap-2">
          {[1, 2, 3, 4, 5].map((star) => (
            <button
              key={star}
              onClick={() => setReviewRating(star)}
              className={`p-2 rounded-[8px] border ${
                reviewRating >= star
                  ? "bg-[#FDF3E3] border-[#C77B45] text-[#C77B45]"
                  : "bg-[#F6F2E9] border-[#E5E0D7] text-[#6F756F]"
              }`}
            >
              <Star className="w-4 h-4 fill-current" />
            </button>
          ))}
        </div>
        <textarea
          rows={3}
          value={reviewText}
          onChange={(e) => setReviewText(e.target.value)}
          placeholder="Was the bay unobstructed and did the charger start on the first try?"
          className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
        />
        <div className="flex justify-end gap-2">
          <button
            onClick={onClose}
            className="px-4 py-2 rounded-[8px] border border-[#E5E0D7] font-bold"
          >
            Cancel
          </button>
          <button
            onClick={onSubmit}
            className="px-4 py-2 rounded-[8px] bg-[#244B3C] text-white font-bold"
          >
            Submit Review
          </button>
        </div>
      </div>
    </div>
  );
});

// --- src/pages/LandingPage.tsx ---

interface LandingPageProps {
  searchQuery: string;
  setSearchQuery: (q: string) => void;
  needCharging: boolean;
  setNeedCharging: React.Dispatch<React.SetStateAction<boolean>>;
  openFaq: number;
  setOpenFaq: (idx: number) => void;
  mobileMenuOpen: boolean;
  setMobileMenuOpen: React.Dispatch<React.SetStateAction<boolean>>;
  setParkingDestination: (dest: string) => void;
  setParkingDestinationSubmitted: (submitted: boolean) => void;
  navigateTo: (entry: HistoryEntry) => void;
  onDemoLogin: (role: UserRole) => void;
  onOpenAuth: (mode: "LOGIN" | "REGISTER") => void;
  onOpenStayPreview: () => void;
  canGoBack: boolean;
  canGoForward: boolean;
  goBack: () => void;
  goForward: () => void;
  currentLabel: string;
}

const LandingPage = React.memo(function LandingPage({
  searchQuery,
  setSearchQuery,
  needCharging,
  setNeedCharging,
  openFaq,
  setOpenFaq,
  mobileMenuOpen,
  setMobileMenuOpen,
  setParkingDestination,
  setParkingDestinationSubmitted,
  navigateTo,
  onDemoLogin,
  onOpenAuth,
  onOpenStayPreview,
  canGoBack,
  canGoForward,
  goBack,
  goForward,
  currentLabel,
}: LandingPageProps) {
  return (
    <>
      <header className="sticky top-0 z-40 border-b bg-[#19382F]/95 backdrop-blur-md border-white/10 text-white">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
          <div className="flex items-center gap-3">
            <button
              onClick={() => navigateTo({ page: "LANDING", label: "Home" })}
            >
              <ParkVoltLogo light />
            </button>
            <div className="hidden sm:block ml-2">
              <NavHistoryControls
                variant="dark"
                canGoBack={canGoBack}
                canGoForward={canGoForward}
                goBack={goBack}
                goForward={goForward}
                currentLabel={currentLabel}
              />
            </div>
          </div>

          <nav className="hidden lg:flex items-center gap-6 text-sm font-semibold text-white/85">
            <button
              onClick={() => navigateTo({ page: "LANDING", label: "Home" })}
              className="text-white border-b-2 border-[#E6BC73] pb-0.5"
            >
              Home
            </button>
            <button
              onClick={() => {
                setParkingDestinationSubmitted(false);
                navigateTo({ page: "FIND_PARKING", label: "Find Parking" });
              }}
              className="hover:text-[#E6BC73] transition"
            >
              Find Parking
            </button>
            <button
              onClick={() =>
                navigateTo({
                  page: "FIND_CHARGING",
                  label: "Find Charging Point",
                })
              }
              className="hover:text-[#E6BC73] transition"
            >
              EV Charging
            </button>
            <a href="#how-it-works" className="hover:text-[#E6BC73] transition">
              How It Works
            </a>
            <button
              onClick={() => onDemoLogin("HOST")}
              className="hover:text-[#E6BC73] transition"
            >
              Become a Host
            </button>
            <button
              onClick={() => onDemoLogin("ADMIN")}
              className="hover:text-[#E6BC73] transition"
            >
              Admin Demo
            </button>
          </nav>

          <div className="hidden sm:flex items-center gap-3">
            <button
              onClick={() => onOpenAuth("LOGIN")}
              className="px-4 py-2 text-sm font-semibold text-white/90 hover:text-white transition"
            >
              Login
            </button>
            <button
              onClick={() => onOpenAuth("REGISTER")}
              className="px-4 py-2 rounded-[8px] bg-[#E6BC73] hover:bg-[#dcae5c] text-[#19382F] text-sm font-bold transition shadow-sm"
            >
              Sign Up
            </button>
          </div>

          <button
            onClick={() => setMobileMenuOpen((v) => !v)}
            className="lg:hidden p-2 rounded-[8px] bg-white/10 text-white"
            aria-label="Toggle Menu"
          >
            {mobileMenuOpen ? (
              <X className="w-5 h-5" />
            ) : (
              <Menu className="w-5 h-5" />
            )}
          </button>
        </div>

        {mobileMenuOpen && (
          <div className="lg:hidden bg-[#19382F] border-t border-white/10 px-4 py-4 space-y-2.5 text-sm font-semibold">
            <button
              onClick={() => {
                setMobileMenuOpen(false);
                setParkingDestinationSubmitted(false);
                navigateTo({ page: "FIND_PARKING", label: "Find Parking" });
              }}
              className="block w-full text-left py-2 text-white"
            >
              Find Parking
            </button>
            <button
              onClick={() => {
                setMobileMenuOpen(false);
                navigateTo({
                  page: "FIND_CHARGING",
                  label: "Find Charging Point",
                });
              }}
              className="block w-full text-left py-2 text-white"
            >
              Find EV Charging Point
            </button>
            <button
              onClick={() => {
                setMobileMenuOpen(false);
                onDemoLogin("CUSTOMER");
              }}
              className="block w-full text-left py-2 text-[#E6BC73]"
            >
              Driver Dashboard Demo
            </button>
            <button
              onClick={() => {
                setMobileMenuOpen(false);
                onDemoLogin("HOST");
              }}
              className="block w-full text-left py-2 text-white/85"
            >
              Become a Host (Portal)
            </button>
            <button
              onClick={() => {
                setMobileMenuOpen(false);
                onDemoLogin("ADMIN");
              }}
              className="block w-full text-left py-2 text-white/85"
            >
              Admin Console Demo
            </button>
          </div>
        )}
      </header>

      <main className="flex-1">
        {/* HERO SECTION */}
        <section className="relative bg-[#19382F] text-white overflow-hidden pb-20 pt-14 lg:pt-20">
          <img
            src="https://images.unsplash.com/photo-1593941707882-a5bba14938c7?auto=format&fit=crop&w=1600&q=80"
            alt="EV charging at a commercial hotel"
            className="absolute inset-0 w-full h-full object-cover opacity-35"
          />
          <div className="absolute inset-0 bg-gradient-to-r from-[#0E261E] via-[#19382F]/85 to-[#19382F]/40" />

          <div className="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="max-w-2xl space-y-6">
              <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/20 text-xs font-semibold text-[#E9EFE6]">
                <Sparkles className="w-3.5 h-3.5 text-[#E6BC73]" />
                Pune Commercial Pilot · Beckn/UBC &amp; OCPP-Ready Architecture
              </div>

              <h1 className="font-editorial text-4xl sm:text-5xl lg:text-6xl leading-[1.08] tracking-tight">
                Your Parking.
                <br />
                Your Charging.
                <br />
                <span className="text-[#E6BC73]">One Smart Reservation.</span>
              </h1>

              <p className="text-sm sm:text-base text-white/80 max-w-xl leading-relaxed">
                Discover and reserve verified parking spaces with compatible EV
                charging facilities across Pune hotels, offices, and malls.
                Guaranteed bay locks, Charge-Confidence scores, and signed QR
                access.
              </p>

              <div className="flex flex-wrap items-center gap-3 pt-1">
                <button
                  onClick={() => {
                    setParkingDestinationSubmitted(false);
                    navigateTo({
                      page: "FIND_PARKING",
                      label: "Find Parking",
                    });
                  }}
                  className="px-6 py-3 rounded-[8px] bg-[#E6BC73] hover:bg-[#dcae5c] text-[#19382F] text-sm font-extrabold flex items-center gap-2 transition shadow-md"
                >
                  Find Parking <ArrowRight className="w-4 h-4" />
                </button>
                <button
                  onClick={() =>
                    navigateTo({
                      page: "FIND_CHARGING",
                      label: "Find Charging Point",
                    })
                  }
                  className="px-6 py-3 rounded-[8px] bg-[#244B3C] hover:bg-[#1C6B4B] border border-white/25 text-white text-sm font-bold flex items-center gap-2 transition"
                >
                  <Zap className="w-4 h-4 text-[#E6BC73]" /> Find Charging
                </button>
                <button
                  onClick={() => onDemoLogin("HOST")}
                  className="px-5 py-3 rounded-[8px] border border-white/40 hover:bg-white/10 text-white text-sm font-bold transition"
                >
                  Become a Host
                </button>
              </div>
            </div>

            {/* OVERLAPPING SOFT WHITE SEARCH BAR */}
            <div className="mt-12 bg-[#FFFDF9] text-[#292D2A] p-3 rounded-[16px] shadow-xl border border-[#E5E0D7] grid md:grid-cols-12 gap-2.5 items-center">
              <div className="md:col-span-4 flex items-center gap-2.5 px-3 py-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <MapPin className="w-4 h-4 text-[#244B3C] shrink-0" />
                <input
                  type="text"
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                  placeholder="Pune locality or hub..."
                  className="w-full bg-transparent text-sm font-semibold focus:outline-none"
                />
              </div>

              <div className="md:col-span-3 flex items-center gap-2.5 px-3 py-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <Calendar className="w-4 h-4 text-[#244B3C] shrink-0" />
                <span className="text-sm font-semibold truncate">
                  Today · 14:00 – 17:00
                </span>
              </div>

              <div className="md:col-span-2 flex items-center gap-2 px-3 py-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <Car className="w-4 h-4 text-[#244B3C] shrink-0" />
                <span className="text-sm font-semibold truncate">
                  Electric Car
                </span>
              </div>

              <button
                onClick={() => setNeedCharging((v) => !v)}
                className={`md:col-span-2 flex items-center justify-between px-3 py-2.5 rounded-[10px] border text-sm font-semibold transition ${
                  needCharging
                    ? "bg-[#E9EFE6] border-[#244B3C] text-[#244B3C]"
                    : "bg-[#F6F2E9] border-[#E5E0D7] text-[#6F756F]"
                }`}
              >
                <span className="flex items-center gap-1.5">
                  <Zap className="w-4 h-4" /> Charging
                </span>
                <span
                  className={`w-8 h-4 rounded-full p-0.5 transition ${
                    needCharging ? "bg-[#244B3C]" : "bg-[#A8B7A0]"
                  }`}
                >
                  <span
                    className={`block w-3 h-3 rounded-full bg-white transition-transform ${
                      needCharging ? "translate-x-4" : "translate-x-0"
                    }`}
                  />
                </span>
              </button>

              <button
                onClick={() => {
                  if (needCharging) {
                    navigateTo({
                      page: "FIND_CHARGING",
                      label: "Find Charging Point",
                    });
                  } else {
                    setParkingDestination(searchQuery);
                    setParkingDestinationSubmitted(true);
                    navigateTo({
                      page: "FIND_PARKING",
                      label: "Find Parking",
                    });
                  }
                }}
                className="md:col-span-1 h-11 rounded-[10px] bg-[#19382F] hover:bg-[#244B3C] text-white flex items-center justify-center transition"
                aria-label="Search parking"
              >
                <Search className="w-5 h-5" />
              </button>
            </div>
          </div>
        </section>

        {/* 4-BADGE TRUST STRIP */}
        <section className="bg-[#EFECE3] border-b border-[#E5E0D7]">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 grid grid-cols-2 lg:grid-cols-4 gap-4">
            {[
              { icon: ShieldCheck, label: "Verified Commercial Hosts" },
              { icon: Zap, label: "EV Connector Compatibility" },
              { icon: Sparkles, label: "AI-Powered Dynamic Pricing" },
              { icon: Lock, label: "DPDP & Signed QR Security" },
            ].map((item, idx) => (
              <div
                key={idx}
                className="flex items-center justify-center gap-2.5 text-sm font-bold text-[#292D2A]"
              >
                <item.icon className="w-5 h-5 text-[#244B3C]" />
                <span>{item.label}</span>
              </div>
            ))}
          </div>
        </section>

        {/* HOW IT WORKS + STAY + PARK + CHARGE CARD */}
        <section
          id="how-it-works"
          className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 grid lg:grid-cols-12 gap-10 items-center"
        >
          <div className="lg:col-span-7 space-y-6">
            <div>
              <h2 className="font-editorial text-3xl sm:text-4xl text-[#292D2A]">
                How It Works
              </h2>
              <p className="text-sm text-[#6F756F] mt-1">
                A seamless reservation experience from search to charge.
              </p>
            </div>
            <div className="grid grid-cols-2 sm:grid-cols-4 gap-4">
              {[
                {
                  num: "1",
                  icon: Search,
                  title: "Find Parking",
                  desc: "Filter by EV connector & confidence.",
                },
                {
                  num: "2",
                  icon: Calendar,
                  title: "Book Instantly",
                  desc: "Atomic bay + charger lock.",
                },
                {
                  num: "3",
                  icon: Lock,
                  title: "Access Securely",
                  desc: "Signed time-bound QR pass.",
                },
                {
                  num: "4",
                  icon: Zap,
                  title: "Charge Confidently",
                  desc: "Track kWh & GST receipt.",
                },
              ].map((step) => (
                <div
                  key={step.num}
                  className="bg-[#FFFDF9] p-4 rounded-[14px] border border-[#E5E0D7] space-y-2"
                >
                  <div className="w-7 h-7 rounded-full bg-[#19382F] text-white text-xs font-bold flex items-center justify-center">
                    {step.num}
                  </div>
                  <step.icon className="w-5 h-5 text-[#244B3C]" />
                  <p className="text-sm font-bold text-[#292D2A]">
                    {step.title}
                  </p>
                  <p className="text-xs text-[#6F756F]">{step.desc}</p>
                </div>
              ))}
            </div>
          </div>

          <div className="lg:col-span-5">
            <div
              onClick={onOpenStayPreview}
              className="relative h-64 rounded-[20px] overflow-hidden cursor-pointer group border border-[#E5E0D7] shadow-md"
            >
              <img
                src="https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&w=900&q=80"
                alt="Stay Park Charge hotel bundle"
                className="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-[#0E261E] via-[#19382F]/50 to-transparent" />
              <div className="absolute bottom-5 left-5 right-5 flex items-end justify-between text-white">
                <div>
                  <Badge variant="gold">Vision Bundle Preview</Badge>
                  <h3 className="font-editorial text-2xl mt-2">
                    Stay + Park + Charge
                  </h3>
                  <p className="text-xs text-white/85 mt-0.5">
                    One booking. Hotel room, reserved bay &amp; overnight EV
                    charging.
                  </p>
                </div>
                <div className="w-10 h-10 rounded-full bg-white/20 backdrop-blur-sm flex items-center justify-center shrink-0">
                  <ArrowRight className="w-5 h-5" />
                </div>
              </div>
            </div>
          </div>
        </section>

        {/* FAQ ACCORDION */}
        <section className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 pb-16 space-y-4">
          <h2 className="font-editorial text-3xl text-center text-[#292D2A]">
            Frequently Asked Questions
          </h2>
          {[
            {
              q: "How does ParkVolt prevent double-booking of EV charging bays?",
              a: "Every checkout acquires a 10-minute atomic lock backed by PostgreSQL btree_gist exclusion constraints on both the parking slot and linked charger.",
            },
            {
              q: "What is the Charge-Confidence Score?",
              a: "A transparent 0–100 reliability rating combining Admin KYC & AI photo verification (40%), historical session completion rate (35%), and verified driver bay-unobstructed feedback (25%).",
            },
            {
              q: "Why does the Pune pilot focus on commercial properties?",
              a: "Hotels, IT parks, hospitals, and malls have dedicated security, commercial property cover, and complementary idle hours without residential society bylaw friction.",
            },
          ].map((faq, idx) => (
            <div
              key={idx}
              className="bg-[#FFFDF9] rounded-[14px] border border-[#E5E0D7] overflow-hidden"
            >
              <button
                onClick={() => setOpenFaq(openFaq === idx ? -1 : idx)}
                className="w-full px-5 py-4 flex items-center justify-between text-left font-bold text-sm text-[#292D2A]"
              >
                <span>{faq.q}</span>
                <ChevronDown
                  className={`w-4 h-4 text-[#6F756F] transition-transform ${
                    openFaq === idx ? "rotate-180" : ""
                  }`}
                />
              </button>
              {openFaq === idx && (
                <div className="px-5 pb-4 text-xs sm:text-sm text-[#6F756F] leading-relaxed border-t border-[#E5E0D7]/60 pt-3">
                  {faq.a}
                </div>
              )}
            </div>
          ))}
        </section>
      </main>

      <footer className="bg-[#19382F] text-white mt-auto">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
          <ParkVoltLogo light />
          <p className="text-xs text-white/70 text-center sm:text-right">
            ParkVolt · Pune Commercial Pilot · Open Beckn/UBC &amp; OCPP-Ready
            Architecture · DPDP Compliant
          </p>
        </div>
      </footer>
    </>
  );
});

// --- src/pages/CustomerDashboardPage.tsx ---

interface CustomerDashboardPageProps {
  currentUser: User | null;
  customerTab: CustomerTab;
  societyVerifStatus: SocietyVerificationStatus;
  setSocietyStep: (step: number) => void;
  searchQuery: string;
  setSearchQuery: (q: string) => void;
  setParkingDestination: (dest: string) => void;
  setParkingDestinationSubmitted: (submitted: boolean) => void;
  bookings: Booking[];
  bothAvailableHubs: Property[];
  approvedProperties: Property[];
  selectedMapPropId: string;
  setSelectedMapPropId: (id: string) => void;
  openPropertyCheckout: (prop: Property, preferredMode?: BookingMode) => void;
  onCancelBooking: (bk: Booking) => void;
  onOpenReviewModal: (bk: Booking) => void;
  userVehicles: Vehicle[];
  activeVehicle: Vehicle;
  setActiveVehicleId: (id: string) => void;
  onOpenAddVehicle: () => void;
  properties: Property[];
  supportMessage: string;
  setSupportMessage: (msg: string) => void;
  onSubmitSupport: (e: React.FormEvent) => void;
  dpdpConsent: boolean;
  setDpdpConsent: (val: boolean) => void;
  locationConsent: boolean;
  onToggleLocationConsent: (val: boolean) => void;
  navigateTo: (entry: HistoryEntry) => void;
  showToast: (message: string, type?: "success" | "error") => void;
}

const CustomerDashboardPage = React.memo(
  function CustomerDashboardPage({
    currentUser,
    customerTab,
    societyVerifStatus,
    setSocietyStep,
    searchQuery,
    setSearchQuery,
    setParkingDestination,
    setParkingDestinationSubmitted,
    bookings,
    bothAvailableHubs,
    approvedProperties,
    selectedMapPropId,
    setSelectedMapPropId,
    openPropertyCheckout,
    onCancelBooking,
    onOpenReviewModal,
    userVehicles,
    activeVehicle,
    setActiveVehicleId,
    onOpenAddVehicle,
    properties,
    supportMessage,
    setSupportMessage,
    onSubmitSupport,
    dpdpConsent,
    setDpdpConsent,
    locationConsent,
    onToggleLocationConsent,
    navigateTo,
    showToast,
  }: CustomerDashboardPageProps) {
    return (
      <main className="flex-1 p-5 sm:p-7 max-w-6xl w-full mx-auto space-y-6">
        <div className="flex items-center justify-between gap-4">
          <div>
            <h1 className="text-2xl sm:text-3xl font-extrabold text-[#292D2A] tracking-tight">
              Good morning, {currentUser?.name?.split(" ")[0] || "Aarav"}!
            </h1>
            <p className="text-xs sm:text-sm text-[#6F756F] mt-0.5">
              Ready to find your next parking spot?
            </p>
          </div>
          <div className="flex items-center gap-3.5">
            <button
              onClick={() =>
                showToast("All bookings & charger alerts are up to date.")
              }
              className="relative p-2.5 rounded-full bg-[#FFFDF9] border border-[#E5E0D7] text-[#292D2A] hover:bg-[#E9EFE6] transition"
              aria-label="Notifications"
            >
              <Bell className="w-4 h-4" />
              <span className="absolute top-2 right-2 w-2 h-2 rounded-full bg-[#C77B45]" />
            </button>
            <div className="w-10 h-10 rounded-full bg-[#244B3C] text-white font-bold text-xs flex items-center justify-center border-2 border-[#FFFDF9] shadow-sm">
              {currentUser?.name
                ? currentUser.name
                    .split(" ")
                    .map((n) => n[0])
                    .join("")
                    .slice(0, 2)
                : "AM"}
            </div>
          </div>
        </div>

        {customerTab === "DASHBOARD" && (
          <div className="grid lg:grid-cols-12 gap-6 items-stretch">
            <div className="lg:col-span-8 space-y-5 flex flex-col justify-between">
              <div className="space-y-5">
                {societyVerifStatus !== "VERIFIED" && (
                  <div
                    className={`p-3.5 rounded-[14px] border flex flex-col sm:flex-row sm:items-center justify-between gap-3 ${
                      societyVerifStatus === "ACTION_REQUIRED" ||
                      societyVerifStatus === "REJECTED"
                        ? "bg-[#FBECEB] border-[#B84A43]/40 text-[#B84A43]"
                        : societyVerifStatus === "PENDING_REVIEW"
                        ? "bg-[#FDF3E3] border-[#C77B45]/40 text-[#B77932]"
                        : "bg-[#E9EFE6] border-[#A8B7A0] text-[#244B3C]"
                    }`}
                  >
                    <div className="flex items-center gap-2.5 text-xs">
                      <ShieldCheck className="w-4 h-4 shrink-0" />
                      <div>
                        <p className="font-extrabold">
                          {societyVerifStatus === "PENDING_REVIEW"
                            ? "Society Entry Verification Under Review"
                            : societyVerifStatus === "ACTION_REQUIRED"
                            ? "Action Required: Update Flagged Verification Document"
                            : societyVerifStatus === "REJECTED"
                            ? "Society Entry Verification Rejected"
                            : "Complete Society Entry Verification (Identity & Vehicle)"}
                        </p>
                        <p className="opacity-85">
                          {societyVerifStatus === "PENDING_REVIEW"
                            ? "Usually approved by the Society Manager within 2–4 hours."
                            : "Verify your ID and vehicle once to unlock gated society QR access."}
                        </p>
                      </div>
                    </div>
                    <button
                      onClick={() => {
                        if (
                          societyVerifStatus === "PENDING_REVIEW" ||
                          societyVerifStatus === "REJECTED"
                        ) {
                          setSocietyStep(5);
                        }
                        navigateTo({
                          page: "SOCIETY_VERIFICATION",
                          label: "Society Entry Verification",
                        });
                      }}
                      className="px-3.5 py-2 rounded-[8px] bg-[#19382F] hover:bg-[#244B3C] text-white text-xs font-bold shrink-0 transition"
                    >
                      {societyVerifStatus === "PENDING_REVIEW"
                        ? "View Status"
                        : societyVerifStatus === "ACTION_REQUIRED"
                        ? "Fix Now →"
                        : "Verify Now →"}
                    </button>
                  </div>
                )}

                <div className="bg-[#FFFDF9] p-1.5 rounded-[12px] border border-[#E5E0D7] flex items-center gap-2 shadow-sm">
                  <Search className="w-4 h-4 text-[#6F756F] ml-3 shrink-0" />
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder="Search for parking or charging near you..."
                    onKeyDown={(e) => {
                      if (e.key === "Enter") {
                        setParkingDestination(searchQuery);
                        setParkingDestinationSubmitted(true);
                        navigateTo({
                          page: "FIND_PARKING",
                          label: "Find Parking",
                        });
                      }
                    }}
                    className="flex-1 bg-transparent text-sm text-[#292D2A] placeholder:text-[#6F756F] focus:outline-none py-2"
                  />
                  <button
                    onClick={() => {
                      setParkingDestination(searchQuery);
                      setParkingDestinationSubmitted(true);
                      navigateTo({
                        page: "FIND_PARKING",
                        label: "Find Parking",
                      });
                    }}
                    className="w-11 h-10 rounded-[10px] bg-[#19382F] hover:bg-[#244B3C] text-white flex items-center justify-center shrink-0 transition"
                    aria-label="Search"
                  >
                    <Search className="w-4 h-4" />
                  </button>
                </div>

                {/* Quick Launch: Two Dedicated Dashboards */}
                <div className="grid sm:grid-cols-2 gap-3">
                  <button
                    onClick={() => {
                      setParkingDestinationSubmitted(false);
                      navigateTo({
                        page: "FIND_PARKING",
                        label: "Find Parking",
                      });
                    }}
                    className="p-4 rounded-[14px] bg-[#FFFDF9] border border-[#E5E0D7] hover:border-[#244B3C] text-left flex items-center justify-between gap-3 transition group"
                  >
                    <div className="flex items-center gap-3">
                      <div className="w-10 h-10 rounded-[10px] bg-[#E9EFE6] text-[#244B3C] flex items-center justify-center shrink-0">
                        <Car className="w-5 h-5" />
                      </div>
                      <div>
                        <p className="text-sm font-extrabold text-[#292D2A]">
                          Find Parking Dashboard
                        </p>
                        <p className="text-[11px] text-[#6F756F]">
                          Tell us where you&apos;re going → book nearby spots
                        </p>
                      </div>
                    </div>
                    <ArrowRight className="w-4 h-4 text-[#244B3C] group-hover:translate-x-0.5 transition" />
                  </button>

                  <button
                    onClick={() =>
                      navigateTo({
                        page: "FIND_CHARGING",
                        label: "Find Charging Point",
                      })
                    }
                    className="p-4 rounded-[14px] bg-[#19382F] text-white hover:bg-[#244B3C] text-left flex items-center justify-between gap-3 transition group"
                  >
                    <div className="flex items-center gap-3">
                      <div className="w-10 h-10 rounded-[10px] bg-white/15 text-[#E6BC73] flex items-center justify-center shrink-0">
                        <Zap className="w-5 h-5" />
                      </div>
                      <div>
                        <p className="text-sm font-extrabold">
                          Find Charging Point
                        </p>
                        <p className="text-[11px] text-white/75">
                          Filter by Type 2 / CCS2, kW speed &amp; solar hours
                        </p>
                      </div>
                    </div>
                    <ArrowRight className="w-4 h-4 text-[#E6BC73] group-hover:translate-x-0.5 transition" />
                  </button>
                </div>

                <div className="grid sm:grid-cols-2 gap-4">
                  <div className="bg-[#FFFDF9] p-4 rounded-[16px] border border-[#E5E0D7] shadow-sm space-y-3">
                    <div className="flex items-center justify-between">
                      <p className="text-xs font-extrabold text-[#292D2A]">
                        Upcoming Booking
                      </p>
                      <span className="text-[#6F756F] text-xs">→</span>
                    </div>
                    {bookings[0] ? (
                      <div className="flex items-center gap-3">
                        <img
                          src={bookings[0].image}
                          alt={bookings[0].propertyName}
                          className="w-14 h-14 rounded-[10px] object-cover shrink-0"
                        />
                        <div className="min-w-0">
                          <p className="text-sm font-bold text-[#292D2A] truncate">
                            {bookings[0].propertyName}
                          </p>
                          <p className="text-xs text-[#6F756F] mt-0.5">
                            {bookings[0].date} · {bookings[0].startTime}
                          </p>
                          <button
                            onClick={() =>
                              navigateTo({
                                page: "QR_SESSION",
                                bookingId: bookings[0].id,
                                label: `QR Pass · ${bookings[0].ref}`,
                              })
                            }
                            className="text-xs font-bold text-[#244B3C] hover:underline mt-1 inline-block"
                          >
                            View Details →
                          </button>
                        </div>
                      </div>
                    ) : (
                      <p className="text-xs text-[#6F756F]">
                        No upcoming reservations.
                      </p>
                    )}
                  </div>

                  <div className="bg-[#FFFDF9] p-4 rounded-[16px] border border-[#E5E0D7] shadow-sm flex items-center justify-between">
                    <div>
                      <p className="text-xs font-extrabold text-[#292D2A]">
                        Total Savings
                      </p>
                      <p className="text-3xl font-extrabold text-[#292D2A] mt-1">
                        ₹450
                      </p>
                      <p className="text-xs text-[#6F756F] mt-0.5">
                        vs last month
                      </p>
                    </div>
                    <svg className="w-24 h-14" viewBox="0 0 96 52">
                      <polyline
                        fill="none"
                        stroke="#1C8C5A"
                        strokeWidth="3.2"
                        strokeLinecap="round"
                        strokeLinejoin="round"
                        points="6,42 28,26 48,32 70,14 88,8"
                      />
                      <circle cx="88" cy="8" r="4" fill="#1C8C5A" />
                    </svg>
                  </div>
                </div>
              </div>

              {/* Both Available at Same Place 3-Card Row */}
              <div className="space-y-3">
                <div className="flex items-center justify-between">
                  <h2 className="text-base font-extrabold text-[#292D2A]">
                    Both Available at Same Place (Park + Charge)
                  </h2>
                  <button
                    onClick={() =>
                      navigateTo({
                        page: "FIND_CHARGING",
                        label: "Find Charging Point",
                      })
                    }
                    className="text-xs font-bold text-[#244B3C] hover:underline"
                  >
                    View All →
                  </button>
                </div>
                <div className="grid sm:grid-cols-3 gap-4">
                  {bothAvailableHubs.slice(0, 3).map((p) => (
                    <div
                      key={p.id}
                      onClick={() => openPropertyCheckout(p, "PARK_CHARGE")}
                      className="bg-[#FFFDF9] rounded-[16px] border border-[#E5E0D7] shadow-sm overflow-hidden cursor-pointer hover:border-[#244B3C] transition group"
                    >
                      <img
                        src={p.image}
                        alt={p.name}
                        className="w-full h-28 object-cover group-hover:scale-105 transition duration-300"
                      />
                      <div className="p-3.5">
                        <p className="text-sm font-bold text-[#292D2A] truncate">
                          {p.name}
                        </p>
                        <p className="text-xs text-[#6F756F] flex items-center gap-1 mt-1">
                          <Star className="w-3.5 h-3.5 text-[#E59824] fill-current" />
                          <span className="font-bold text-[#292D2A]">
                            {p.rating}
                          </span>{" "}
                          · {p.distanceKm} km
                        </p>
                        <p className="text-xs font-extrabold text-[#244B3C] mt-1.5">
                          ₹{p.baseHourlyRate}/hr + ₹{p.ratePerKwh}/kWh
                        </p>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            </div>

            <div className="lg:col-span-4">
              <LightPuneMap
                properties={approvedProperties}
                selectedId={selectedMapPropId}
                onSelect={setSelectedMapPropId}
                onViewDetails={openPropertyCheckout}
                heightClass="h-full min-h-[430px]"
                tooltipStyle="floating"
              />
            </div>
          </div>
        )}

        {customerTab === "BOOKINGS" && (
          <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-4">
            <div className="flex items-center justify-between">
              <div>
                <h2 className="text-base font-extrabold text-[#292D2A]">
                  My Bookings &amp; Tiered Cancellations
                </h2>
                <p className="text-xs text-[#6F756F]">
                  100% refund &gt;2h before arrival · 50% between 30m–2h
                </p>
              </div>
              <button
                onClick={() => {
                  setParkingDestinationSubmitted(false);
                  navigateTo({ page: "FIND_PARKING", label: "Find Parking" });
                }}
                className="px-3.5 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
              >
                + New Booking
              </button>
            </div>
            <div className="space-y-3">
              {bookings.map((bk) => (
                <div
                  key={bk.id}
                  className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] flex flex-col sm:flex-row sm:items-center justify-between gap-4"
                >
                  <div className="flex items-center gap-3">
                    <img
                      src={bk.image}
                      alt=""
                      className="w-14 h-14 rounded-[10px] object-cover"
                    />
                    <div>
                      <div className="flex items-center gap-2 flex-wrap">
                        <span className="font-bold text-sm text-[#292D2A]">
                          {bk.propertyName}
                        </span>
                        <Badge
                          variant={
                            bk.status === "CANCELLED"
                              ? "error"
                              : bk.status === "COMPLETED"
                              ? "success"
                              : "info"
                          }
                        >
                          {bk.status}
                        </Badge>
                      </div>
                      <p className="text-xs text-[#6F756F] mt-0.5">
                        {bk.ref} · Bay {bk.slotCode} · {bk.date} ({bk.startTime}–
                        {bk.endTime}) · ₹{bk.totalAmount}
                      </p>
                    </div>
                  </div>
                  <div className="flex items-center gap-2">
                    {bk.status !== "CANCELLED" && (
                      <button
                        onClick={() =>
                          navigateTo({
                            page: "QR_SESSION",
                            bookingId: bk.id,
                            label: `QR Pass · ${bk.ref}`,
                          })
                        }
                        className="px-3 py-1.5 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
                      >
                        QR &amp; Charging
                      </button>
                    )}
                    {bk.status === "CONFIRMED" && (
                      <button
                        onClick={() => onCancelBooking(bk)}
                        className="px-3 py-1.5 rounded-[8px] border border-[#B84A43] text-[#B84A43] text-xs font-bold hover:bg-[#FBECEB]"
                      >
                        Cancel (100% Refund)
                      </button>
                    )}
                    {bk.status === "COMPLETED" && (
                      <button
                        onClick={() => onOpenReviewModal(bk)}
                        className="px-3 py-1.5 rounded-[8px] border border-[#244B3C] text-[#244B3C] text-xs font-bold"
                      >
                        Rate Hub
                      </button>
                    )}
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {customerTab === "VEHICLES" && (
          <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-4">
            <div className="flex items-center justify-between">
              <div>
                <h2 className="text-base font-extrabold text-[#292D2A]">
                  My Vehicles (EV Garage)
                </h2>
                <p className="text-xs text-[#6F756F]">
                  Plates encrypted at rest with AES-256-GCM. Active EV
                  auto-matches compatible chargers.
                </p>
              </div>
              <button
                onClick={onOpenAddVehicle}
                className="px-3.5 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold flex items-center gap-1.5"
              >
                <Plus className="w-3.5 h-3.5" /> Add EV
              </button>
            </div>
            <div className="grid sm:grid-cols-2 gap-3">
              {userVehicles.map((v) => (
                <div
                  key={v.garageId}
                  onClick={() => setActiveVehicleId(v.garageId)}
                  className={`p-4 rounded-[12px] border cursor-pointer transition ${
                    activeVehicle?.garageId === v.garageId
                      ? "bg-[#E9EFE6] border-[#244B3C]"
                      : "bg-[#F6F2E9] border-[#E5E0D7]"
                  }`}
                >
                  <div className="flex justify-between items-center">
                    <p className="font-bold text-sm text-[#292D2A]">
                      {v.make} {v.model}
                    </p>
                    {activeVehicle?.garageId === v.garageId && (
                      <Badge variant="success">Active</Badge>
                    )}
                  </div>
                  <p className="text-xs text-[#6F756F] mt-1 font-mono">
                    {maskPlate(v.plate)}
                  </p>
                  <p className="text-[11px] text-[#244B3C] font-semibold mt-1">
                    {v.batteryKwh} kWh · {v.connectors.join(" / ")} · Max{" "}
                    {v.maxAcKw} kW AC / {v.maxDcKw} kW DC
                  </p>
                </div>
              ))}
            </div>
          </div>
        )}

        {customerTab === "REVIEWS" && (
          <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-4">
            <div className="flex items-center justify-between">
              <div>
                <h2 className="text-base font-extrabold text-[#292D2A]">
                  Verified Driver Reviews
                </h2>
                <p className="text-xs text-[#6F756F]">
                  Structured feedback directly updates each hub&apos;s
                  Charge-Confidence Score.
                </p>
              </div>
              <button
                onClick={() => onOpenReviewModal(bookings[0])}
                className="px-3.5 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
              >
                + Write Review
              </button>
            </div>
            <div className="grid sm:grid-cols-2 gap-3">
              {properties
                .flatMap((p) =>
                  (p.reviews || []).map((r) => ({
                    ...r,
                    propertyName: p.name,
                  }))
                )
                .map((rev, idx) => (
                  <div
                    key={idx}
                    className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-1.5"
                  >
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-bold text-[#292D2A]">
                        {rev.propertyName}
                      </span>
                      <span className="text-xs font-bold text-[#C77B45]">
                        ★ {rev.rating}.0
                      </span>
                    </div>
                    <p className="text-xs text-[#6F756F]">{rev.text}</p>
                    <p className="text-[11px] text-[#6F756F]">
                      — {rev.user} · {rev.date}
                    </p>
                  </div>
                ))}
            </div>
          </div>
        )}

        {customerTab === "SUPPORT" && (
          <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-5 max-w-2xl">
            <div>
              <h2 className="text-base font-extrabold text-[#292D2A]">
                24/7 Pune Pilot Support
              </h2>
              <p className="text-xs text-[#6F756F]">
                Report an ICE-blocked EV bay, charger fault, or refund inquiry.
              </p>
            </div>
            <form onSubmit={onSubmitSupport} className="space-y-3">
              <textarea
                rows={4}
                required
                placeholder="Describe your issue (e.g., Bay B1-01 blocked, connector fault, or invoice question)..."
                value={supportMessage}
                onChange={(e) => setSupportMessage(e.target.value)}
                className="w-full p-3 rounded-[10px] border border-[#E5E0D7] bg-[#F6F2E9] text-sm"
              />
              <button
                type="submit"
                className="px-5 py-2.5 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-bold"
              >
                Submit Support Request
              </button>
            </form>
          </div>
        )}

        {customerTab === "SETTINGS" && (
          <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-4 max-w-2xl">
            <div>
              <h2 className="text-base font-extrabold text-[#292D2A]">
                Account &amp; DPDP Privacy Settings
              </h2>
              <p className="text-xs text-[#6F756F]">
                Manage consent records under India&apos;s Digital Personal Data
                Protection Act.
              </p>
            </div>
            <div className="space-y-3 text-xs">
              <label className="flex items-center justify-between p-3.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <div>
                  <p className="font-bold text-[#292D2A]">
                    Essential Booking &amp; QR Processing
                  </p>
                  <p className="text-[#6F756F]">
                    Required for atomic bay locks and HMAC-SHA256 gate passes.
                  </p>
                </div>
                <input
                  type="checkbox"
                  checked={dpdpConsent}
                  onChange={(e) => setDpdpConsent(e.target.checked)}
                  className="accent-[#244B3C] w-4 h-4"
                />
              </label>
              <label className="flex items-center justify-between p-3.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <div>
                  <p className="font-bold text-[#292D2A]">
                    Location History &amp; Nearby Hub Suggestions
                  </p>
                  <p className="text-[#6F756F]">
                    Auto-purged every 90 days per DPDP retention schedule.
                  </p>
                </div>
                <input
                  type="checkbox"
                  checked={locationConsent}
                  onChange={(e) => onToggleLocationConsent(e.target.checked)}
                  className="accent-[#244B3C] w-4 h-4"
                />
              </label>
            </div>
          </div>
        )}
      </main>
    );
  }
);

// --- src/pages/FindParkingPage.tsx ---

interface FindParkingPageProps {
  parkingDestination: string;
  setParkingDestination: (dest: string) => void;
  parkingDestinationSubmitted: boolean;
  setParkingDestinationSubmitted: (submitted: boolean) => void;
  parkingArrivalLabel: string;
  setParkingArrivalLabel: (label: string) => void;
  sortBy: SortByOption;
  setSortBy: (sort: SortByOption) => void;
  maxPrice: number;
  setMaxPrice: (price: number) => void;
  coveredOnly: boolean;
  setCoveredOnly: (covered: boolean) => void;
  resetParkingFilters: () => void;
  parkingResults: Property[];
  properties: Property[];
  bothAvailableHubs: Property[];
  selectedMapPropId: string;
  setSelectedMapPropId: (id: string) => void;
  openPropertyCheckout: (prop: Property, preferredMode?: BookingMode) => void;
  onViewParkOnlyDetails: (prop: Property) => void;
  navigateTo: (entry: HistoryEntry) => void;
}

const FindParkingPage = React.memo(function FindParkingPage({
  parkingDestination,
  setParkingDestination,
  parkingDestinationSubmitted,
  setParkingDestinationSubmitted,
  parkingArrivalLabel,
  setParkingArrivalLabel,
  sortBy,
  setSortBy,
  maxPrice,
  setMaxPrice,
  coveredOnly,
  setCoveredOnly,
  resetParkingFilters,
  parkingResults,
  properties,
  bothAvailableHubs,
  selectedMapPropId,
  setSelectedMapPropId,
  openPropertyCheckout,
  onViewParkOnlyDetails,
  navigateTo,
}: FindParkingPageProps) {
  return (
    <main className="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-7 py-6 space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h1 className="text-2xl font-extrabold text-[#292D2A] flex items-center gap-2">
            <Car className="w-6 h-6 text-[#244B3C]" />
            Find Parking Dashboard
          </h1>
          <p className="text-xs text-[#6F756F]">
            Verified commercial bays with instant QR entry and zero
            double-booking.
          </p>
        </div>
        <div className="inline-flex p-1 rounded-[10px] bg-[#EFECE3] border border-[#E5E0D7] self-start">
          <button
            onClick={() =>
              navigateTo({ page: "FIND_PARKING", label: "Find Parking" })
            }
            className="px-3.5 py-1.5 rounded-[8px] bg-[#19382F] text-white text-xs font-bold flex items-center gap-1.5"
          >
            <Car className="w-3.5 h-3.5" /> Find Parking
          </button>
          <button
            onClick={() =>
              navigateTo({
                page: "FIND_CHARGING",
                label: "Find Charging Point",
              })
            }
            className="px-3.5 py-1.5 rounded-[8px] text-[#292D2A] hover:bg-[#FFFDF9] text-xs font-bold flex items-center gap-1.5 transition"
          >
            <Zap className="w-3.5 h-3.5 text-[#244B3C]" /> Find Charging Point
          </button>
        </div>
      </div>

      {/* STEP 1: ASK "WHERE ARE YOU GOING?" FIRST */}
      {!parkingDestinationSubmitted ? (
        <div className="space-y-6">
          <div className="bg-[#FFFDF9] p-6 sm:p-8 rounded-[20px] border border-[#E5E0D7] shadow-sm max-w-3xl mx-auto space-y-6">
            <div className="text-center space-y-2">
              <div className="w-12 h-12 rounded-full bg-[#E9EFE6] text-[#244B3C] mx-auto flex items-center justify-center">
                <Navigation className="w-6 h-6" />
              </div>
              <h2 className="font-editorial text-3xl text-[#292D2A]">
                Where are you going?
              </h2>
              <p className="text-xs sm:text-sm text-[#6F756F]">
                Enter your destination or tap a popular Pune hub to see verified
                nearby parking spots you can reserve immediately.
              </p>
            </div>

            <form
              onSubmit={(e) => {
                e.preventDefault();
                setParkingDestinationSubmitted(true);
              }}
              className="space-y-4"
            >
              <div className="grid sm:grid-cols-12 gap-3">
                <div className="sm:col-span-7 flex items-center gap-2.5 px-3.5 py-3 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] focus-within:border-[#244B3C]">
                  <MapPin className="w-4 h-4 text-[#244B3C] shrink-0" />
                  <input
                    type="text"
                    value={parkingDestination}
                    onChange={(e) => setParkingDestination(e.target.value)}
                    placeholder="e.g., Baner, Wagholi, Hinjewadi, FC Road..."
                    className="w-full bg-transparent text-sm font-semibold text-[#292D2A] placeholder:text-[#6F756F] focus:outline-none"
                  />
                </div>
                <div className="sm:col-span-5 flex items-center gap-2 px-3.5 py-3 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7]">
                  <Clock className="w-4 h-4 text-[#244B3C] shrink-0" />
                  <select
                    value={parkingArrivalLabel}
                    onChange={(e) => setParkingArrivalLabel(e.target.value)}
                    className="w-full bg-transparent text-xs font-bold text-[#292D2A] focus:outline-none"
                  >
                    <option>Today · Now – +3 hrs</option>
                    <option>Today · 18:00 – 21:00</option>
                    <option>Tomorrow · 09:00 – 18:00</option>
                  </select>
                </div>
              </div>

              <div className="space-y-2">
                <p className="text-[11px] font-bold text-[#6F756F] uppercase tracking-wider">
                  Popular Pune Destinations
                </p>
                <div className="flex flex-wrap gap-2">
                  {[
                    "Baner",
                    "Wagholi",
                    "Hinjewadi",
                    "Koregaon Park",
                    "Viman Nagar",
                    "FC Road",
                    "All Pune",
                  ].map((area) => (
                    <button
                      key={area}
                      type="button"
                      onClick={() => {
                        setParkingDestination(area);
                        setParkingDestinationSubmitted(true);
                      }}
                      className="px-3.5 py-1.5 rounded-full bg-[#E9EFE6] hover:bg-[#244B3C] hover:text-white text-[#244B3C] text-xs font-bold transition"
                    >
                      {area}
                    </button>
                  ))}
                </div>
              </div>

              <button
                type="submit"
                className="w-full py-3.5 rounded-[10px] bg-[#19382F] hover:bg-[#244B3C] text-white text-sm font-extrabold flex items-center justify-center gap-2 transition shadow-sm"
              >
                Show Nearby Parking Spots <ArrowRight className="w-4 h-4" />
              </button>
            </form>
          </div>

          {/* Preview Section: Both Available at Same Place */}
          <div className="bg-[#FFFDF9] p-5 rounded-[18px] border border-[#E5E0D7] space-y-4">
            <div className="flex flex-wrap items-center justify-between gap-2">
              <div>
                <div className="flex items-center gap-2">
                  <h3 className="text-base font-extrabold text-[#292D2A]">
                    Need Both Parking &amp; EV Charging at the Same Place?
                  </h3>
                  <Badge variant="gold">Park + Charge</Badge>
                </div>
                <p className="text-xs text-[#6F756F]">
                  Reserve a single bay with a dedicated EV charger attached — no
                  moving your car.
                </p>
              </div>
              <button
                onClick={() =>
                  navigateTo({
                    page: "FIND_CHARGING",
                    label: "Find Charging Point",
                  })
                }
                className="text-xs font-bold text-[#244B3C] hover:underline"
              >
                Explore Charging Dashboard →
              </button>
            </div>
            <div className="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
              {bothAvailableHubs.slice(0, 4).map((p) => (
                <div
                  key={p.id}
                  className="p-3.5 rounded-[14px] bg-[#F6F2E9] border border-[#E5E0D7] flex flex-col justify-between gap-3 hover:border-[#244B3C] transition"
                >
                  <div className="space-y-2">
                    <img
                      src={p.image}
                      alt={p.name}
                      className="w-full h-28 rounded-[10px] object-cover"
                    />
                    <p className="text-sm font-extrabold text-[#292D2A] truncate">
                      {p.name}
                    </p>
                    <p className="text-[11px] text-[#6F756F]">
                      {p.locality} · {p.powerKw} kW ({p.connectors.join(", ")})
                    </p>
                  </div>
                  <div className="flex items-center justify-between pt-2 border-t border-[#E5E0D7]">
                    <span className="text-xs font-extrabold text-[#244B3C]">
                      ₹{p.baseHourlyRate}/hr + ₹{p.ratePerKwh}/kWh
                    </span>
                    <button
                      onClick={() => openPropertyCheckout(p, "PARK_CHARGE")}
                      className="px-2.5 py-1.5 rounded-[8px] bg-[#244B3C] text-white text-[11px] font-bold"
                    >
                      Book Both
                    </button>
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>
      ) : (
        /* STEP 2: NEARBY PARKING RESULTS FOR CHOSEN DESTINATION */
        <div className="space-y-6">
          <div className="bg-[#19382F] text-white p-4 rounded-[16px] flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 rounded-[10px] bg-white/15 text-[#E6BC73] flex items-center justify-center shrink-0">
                <MapPin className="w-5 h-5" />
              </div>
              <div>
                <p className="text-[11px] text-[#A8B7A0] font-bold uppercase tracking-wider">
                  Showing Nearby Parking For
                </p>
                <p className="text-base font-extrabold">
                  {parkingDestination.trim() || "All Pune"} ·{" "}
                  <span className="text-[#E6BC73] font-semibold text-xs">
                    {parkingArrivalLabel}
                  </span>
                </p>
              </div>
            </div>
            <div className="flex items-center gap-2">
              <select
                value={sortBy}
                onChange={(e) => setSortBy(e.target.value as SortByOption)}
                className="px-3 py-2 rounded-[8px] bg-white/10 border border-white/20 text-xs font-bold text-white"
              >
                <option className="text-[#292D2A]" value="CLOSEST">
                  Sort: Closest First
                </option>
                <option className="text-[#292D2A]" value="LOWEST_PRICE">
                  Sort: Lowest ₹/hr
                </option>
                <option className="text-[#292D2A]" value="HIGHEST_CONFIDENCE">
                  Sort: Highest Reliability
                </option>
              </select>
              <button
                onClick={() => setParkingDestinationSubmitted(false)}
                className="px-3.5 py-2 rounded-[8px] bg-[#E6BC73] text-[#19382F] text-xs font-extrabold hover:bg-[#dcae5c] transition"
              >
                Change Destination
              </button>
            </div>
          </div>

          <div className="grid lg:grid-cols-12 gap-6 items-start">
            <div className="lg:col-span-3 bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] space-y-5">
              <div className="flex items-center justify-between">
                <h2 className="text-sm font-extrabold text-[#292D2A]">
                  Parking Filters
                </h2>
                <button
                  onClick={resetParkingFilters}
                  className="text-xs font-bold text-[#244B3C] hover:underline"
                >
                  Reset
                </button>
              </div>
              <div className="space-y-2">
                <label className="text-xs font-bold text-[#292D2A]">
                  Max Hourly Rate: ₹{maxPrice}/hr
                </label>
                <input
                  type="range"
                  min={25}
                  max={100}
                  step={5}
                  value={maxPrice}
                  onChange={(e) => setMaxPrice(Number(e.target.value))}
                  className="w-full accent-[#244B3C]"
                />
              </div>
              <label className="flex items-center justify-between text-xs font-semibold cursor-pointer pt-2 border-t border-[#E5E0D7]">
                <span>Covered Parking Only</span>
                <input
                  type="checkbox"
                  checked={coveredOnly}
                  onChange={(e) => setCoveredOnly(e.target.checked)}
                  className="accent-[#244B3C]"
                />
              </label>
            </div>

            <div className="lg:col-span-9 space-y-5">
              <LightPuneMap
                properties={
                  parkingResults.length > 0 ? parkingResults : properties
                }
                selectedId={selectedMapPropId}
                onSelect={setSelectedMapPropId}
                onViewDetails={onViewParkOnlyDetails}
                heightClass="h-60 sm:h-64"
                tooltipStyle="bottom"
              />

              <div className="space-y-3">
                <h2 className="text-base font-extrabold text-[#292D2A]">
                  Nearby Parking Spots ({parkingResults.length} found)
                </h2>
                {parkingResults.map((p) => (
                  <div
                    key={p.id}
                    className="bg-[#FFFDF9] p-4 rounded-[16px] border border-[#E5E0D7] shadow-sm flex flex-col sm:flex-row gap-4 hover:border-[#244B3C] transition"
                  >
                    <img
                      src={p.image}
                      alt={p.name}
                      className="w-full sm:w-48 h-36 rounded-[12px] object-cover shrink-0"
                    />
                    <div className="flex-1 flex flex-col justify-between gap-2">
                      <div>
                        <div className="flex items-start justify-between gap-2">
                          <div>
                            <h3 className="text-base font-extrabold text-[#292D2A]">
                              {p.name}
                            </h3>
                            <p className="text-xs text-[#6F756F]">
                              {p.locality} · {p.distanceKm} km away ·{" "}
                              {p.hostType}
                            </p>
                          </div>
                          <Badge variant={p.hasCharging ? "gold" : "default"}>
                            {p.hasCharging
                              ? "Parking + EV Charging"
                              : "Parking Only"}
                          </Badge>
                        </div>
                        <div className="flex flex-wrap items-center gap-2 mt-2">
                          {p.covered && (
                            <Badge variant="info">Covered Bay</Badge>
                          )}
                          <Badge variant="success">24/7 Guarded</Badge>
                          <Badge variant="default">
                            ★ {p.rating} ({p.reviewCount})
                          </Badge>
                        </div>
                      </div>
                      <div className="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-[#E5E0D7]/70">
                        <div>
                          <span className="text-lg font-extrabold text-[#292D2A]">
                            ₹{p.baseHourlyRate}
                          </span>
                          <span className="text-xs text-[#6F756F]">
                            /hr parking
                          </span>
                        </div>
                        <div className="flex items-center gap-2">
                          <button
                            onClick={() => openPropertyCheckout(p, "PARK_ONLY")}
                            className="px-4 py-2 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-bold transition"
                          >
                            Book Parking →
                          </button>
                          {p.hasCharging && (
                            <button
                              onClick={() =>
                                openPropertyCheckout(p, "PARK_CHARGE")
                              }
                              className="px-3.5 py-2 rounded-[8px] bg-[#E9EFE6] hover:bg-[#244B3C] hover:text-white text-[#244B3C] text-xs font-bold transition"
                            >
                              Book Park + Charge
                            </button>
                          )}
                        </div>
                      </div>
                    </div>
                  </div>
                ))}

                {parkingResults.length === 0 && (
                  <div className="bg-[#FFFDF9] p-8 rounded-[16px] border border-[#E5E0D7] text-center space-y-2">
                    <p className="font-bold text-sm text-[#292D2A]">
                      No exact parking matches for &quot;{parkingDestination}
                      &quot;.
                    </p>
                    <button
                      onClick={() => setParkingDestination("All Pune")}
                      className="px-4 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
                    >
                      Show All Pune Parking Spots
                    </button>
                  </div>
                )}
              </div>

              {/* Dedicated Section: Both Available at Same Place */}
              <div className="bg-[#E9EFE6]/70 p-5 rounded-[18px] border border-[#A8B7A0] space-y-4">
                <div className="flex flex-wrap items-center justify-between gap-2">
                  <div>
                    <h3 className="text-base font-extrabold text-[#19382F] flex items-center gap-2">
                      <Sparkles className="w-4 h-4 text-[#244B3C]" />
                      Both Parking &amp; EV Charging Available at the Same Place
                    </h3>
                    <p className="text-xs text-[#244B3C]">
                      Verified hubs offering a guaranteed parking bay paired
                      with an active EV charger.
                    </p>
                  </div>
                  <Badge variant="success">
                    {bothAvailableHubs.length} Dual Hubs
                  </Badge>
                </div>
                <div className="grid sm:grid-cols-2 gap-3">
                  {bothAvailableHubs.map((p) => (
                    <div
                      key={p.id}
                      className="bg-[#FFFDF9] p-3.5 rounded-[12px] border border-[#E5E0D7] flex items-center gap-3"
                    >
                      <img
                        src={p.image}
                        alt={p.name}
                        className="w-16 h-16 rounded-[10px] object-cover shrink-0"
                      />
                      <div className="flex-1 min-w-0">
                        <p className="text-xs font-extrabold text-[#292D2A] truncate">
                          {p.name}
                        </p>
                        <p className="text-[11px] text-[#6F756F]">
                          {p.connectors.join(" / ")} · {p.powerKw} kW
                        </p>
                        <p className="text-xs font-bold text-[#244B3C] mt-0.5">
                          ₹{p.baseHourlyRate}/hr + ₹{p.ratePerKwh}/kWh
                        </p>
                      </div>
                      <button
                        onClick={() => openPropertyCheckout(p, "PARK_CHARGE")}
                        className="px-3 py-2 rounded-[8px] bg-[#19382F] text-white text-[11px] font-bold shrink-0"
                      >
                        Book Both
                      </button>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </div>
        </div>
      )}
    </main>
  );
});

// --- src/pages/FindChargingPage.tsx ---

interface FindChargingPageProps {
  activeVehicle: Vehicle;
  searchQuery: string;
  setSearchQuery: (q: string) => void;
  chargingPowerFilter: ChargingPowerFilter;
  setChargingPowerFilter: (f: ChargingPowerFilter) => void;
  selectedConnectors: ConnectorType[];
  setSelectedConnectors: React.Dispatch<React.SetStateAction<ConnectorType[]>>;
  compatibleOnly: boolean;
  setCompatibleOnly: (val: boolean) => void;
  solarOnlyFilter: boolean;
  setSolarOnlyFilter: (val: boolean) => void;
  resetChargingFilters: () => void;
  chargingResults: Property[];
  bothAvailableHubs: Property[];
  isCompatible: (prop: Property) => boolean;
  selectedMapPropId: string;
  setSelectedMapPropId: (id: string) => void;
  openPropertyCheckout: (prop: Property, preferredMode?: BookingMode) => void;
  onViewParkChargeDetails: (prop: Property) => void;
  setParkingDestinationSubmitted: (submitted: boolean) => void;
  navigateTo: (entry: HistoryEntry) => void;
}

const CONNECTOR_OPTIONS: ConnectorType[] = [
  "TYPE2",
  "CCS2",
  "BHARAT_AC001",
  "CHADEMO",
];

const FindChargingPage = React.memo(function FindChargingPage({
  activeVehicle,
  searchQuery,
  setSearchQuery,
  chargingPowerFilter,
  setChargingPowerFilter,
  selectedConnectors,
  setSelectedConnectors,
  compatibleOnly,
  setCompatibleOnly,
  solarOnlyFilter,
  setSolarOnlyFilter,
  resetChargingFilters,
  chargingResults,
  bothAvailableHubs,
  isCompatible,
  selectedMapPropId,
  setSelectedMapPropId,
  openPropertyCheckout,
  onViewParkChargeDetails,
  setParkingDestinationSubmitted,
  navigateTo,
}: FindChargingPageProps) {
  return (
    <main className="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-7 py-6 space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h1 className="text-2xl font-extrabold text-[#292D2A] flex items-center gap-2">
            <Zap className="w-6 h-6 text-[#244B3C]" />
            Find EV Charging Point Dashboard
          </h1>
          <p className="text-xs text-[#6F756F]">
            Active EV:{" "}
            <span className="font-bold text-[#244B3C]">
              {activeVehicle.make} {activeVehicle.model} (
              {activeVehicle.connectors.join(" / ")})
            </span>{" "}
            · Charge-Confidence verified stations
          </p>
        </div>
        <div className="inline-flex p-1 rounded-[10px] bg-[#EFECE3] border border-[#E5E0D7] self-start">
          <button
            onClick={() => {
              setParkingDestinationSubmitted(false);
              navigateTo({ page: "FIND_PARKING", label: "Find Parking" });
            }}
            className="px-3.5 py-1.5 rounded-[8px] text-[#292D2A] hover:bg-[#FFFDF9] text-xs font-bold flex items-center gap-1.5 transition"
          >
            <Car className="w-3.5 h-3.5 text-[#244B3C]" /> Find Parking
          </button>
          <button
            onClick={() =>
              navigateTo({
                page: "FIND_CHARGING",
                label: "Find Charging Point",
              })
            }
            className="px-3.5 py-1.5 rounded-[8px] bg-[#19382F] text-white text-xs font-bold flex items-center gap-1.5"
          >
            <Zap className="w-3.5 h-3.5 text-[#E6BC73]" /> Find Charging Point
          </button>
        </div>
      </div>

      <div className="bg-[#FFFDF9] p-3.5 rounded-[16px] border border-[#E5E0D7] flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3">
        <div className="flex-1 flex items-center gap-2 px-3 py-2 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
          <Search className="w-4 h-4 text-[#6F756F]" />
          <input
            type="text"
            value={searchQuery}
            onChange={(e) => setSearchQuery(e.target.value)}
            placeholder="Search charging station or Pune locality..."
            className="w-full bg-transparent text-xs font-semibold text-[#292D2A] focus:outline-none"
          />
        </div>
        <div className="flex flex-wrap items-center gap-2">
          {(
            [
              { id: "ALL", label: "All Chargers" },
              { id: "AC", label: "AC Destination (≤22 kW)" },
              { id: "DC_FAST", label: "DC Fast (30–60 kW)" },
            ] as const
          ).map((tab) => (
            <button
              key={tab.id}
              onClick={() => setChargingPowerFilter(tab.id)}
              className={`px-3 py-2 rounded-[8px] text-xs font-bold transition ${
                chargingPowerFilter === tab.id
                  ? "bg-[#244B3C] text-white"
                  : "bg-[#F6F2E9] text-[#292D2A] border border-[#E5E0D7]"
              }`}
            >
              {tab.label}
            </button>
          ))}
        </div>
      </div>

      <div className="grid lg:grid-cols-12 gap-6 items-start">
        <div className="lg:col-span-3 bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] space-y-5">
          <div className="flex items-center justify-between">
            <h2 className="text-sm font-extrabold text-[#292D2A]">
              Charger Filters
            </h2>
            <button
              onClick={resetChargingFilters}
              className="text-xs font-bold text-[#244B3C] hover:underline"
            >
              Reset
            </button>
          </div>

          <div className="space-y-2">
            <p className="text-xs font-bold text-[#292D2A]">Connector Type</p>
            {CONNECTOR_OPTIONS.map((c) => (
              <label
                key={c}
                className="flex items-center gap-2 text-xs text-[#292D2A] cursor-pointer"
              >
                <input
                  type="checkbox"
                  checked={selectedConnectors.includes(c)}
                  onChange={(e) =>
                    setSelectedConnectors((prev) =>
                      e.target.checked
                        ? [...prev, c]
                        : prev.filter((x) => x !== c)
                    )
                  }
                  className="accent-[#244B3C]"
                />
                <span>{c}</span>
              </label>
            ))}
          </div>

          <div className="space-y-2.5 pt-2 border-t border-[#E5E0D7]">
            <label className="flex items-center justify-between text-xs font-semibold cursor-pointer">
              <span>My EV Compatible Only</span>
              <input
                type="checkbox"
                checked={compatibleOnly}
                onChange={(e) => setCompatibleOnly(e.target.checked)}
                className="accent-[#244B3C]"
              />
            </label>
            <label className="flex items-center justify-between text-xs font-semibold cursor-pointer">
              <span className="flex items-center gap-1">
                <Sun className="w-3.5 h-3.5 text-[#C77B45]" /> Solar Saver
                Window
              </span>
              <input
                type="checkbox"
                checked={solarOnlyFilter}
                onChange={(e) => setSolarOnlyFilter(e.target.checked)}
                className="accent-[#244B3C]"
              />
            </label>
          </div>
        </div>

        <div className="lg:col-span-9 space-y-5">
          <LightPuneMap
            properties={
              chargingResults.length > 0 ? chargingResults : bothAvailableHubs
            }
            selectedId={selectedMapPropId}
            onSelect={setSelectedMapPropId}
            onViewDetails={onViewParkChargeDetails}
            heightClass="h-60 sm:h-64"
            tooltipStyle="bottom"
          />

          <div className="p-4 rounded-[14px] bg-[#E9EFE6] border border-[#A8B7A0] flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div className="flex items-center gap-2.5 text-xs text-[#19382F]">
              <CheckCircle2 className="w-4 h-4 text-[#244B3C] shrink-0" />
              <span>
                <strong>Both Available at the Same Place:</strong> Every
                verified EV charger below includes an atomically locked parking
                bay so you never face ICE-ing.
              </span>
            </div>
            <Badge variant="success">
              {bothAvailableHubs.length} Park + Charge Hubs
            </Badge>
          </div>

          <div className="space-y-4">
            {chargingResults.map((p) => {
              const compat = isCompatible(p);
              return (
                <div
                  key={p.id}
                  className="bg-[#FFFDF9] p-4 rounded-[16px] border border-[#E5E0D7] shadow-sm flex flex-col sm:flex-row gap-4 hover:border-[#244B3C] transition"
                >
                  <img
                    src={p.image}
                    alt={p.name}
                    className="w-full sm:w-52 h-40 rounded-[12px] object-cover shrink-0"
                  />
                  <div className="flex-1 flex flex-col justify-between gap-2">
                    <div>
                      <div className="flex items-start justify-between gap-2">
                        <div>
                          <h3 className="text-base font-extrabold text-[#292D2A]">
                            {p.name}
                          </h3>
                          <p className="text-xs text-[#6F756F]">
                            {p.locality} · {p.distanceKm} km away ·{" "}
                            {p.solarWindow}
                          </p>
                        </div>
                        <Badge variant="success">
                          Confidence {p.chargeConfidence}/100
                        </Badge>
                      </div>

                      <div className="flex flex-wrap items-center gap-2 mt-2.5">
                        <Badge variant={compat ? "success" : "warning"}>
                          {compat
                            ? `EV Compatible (${p.connectors.join(", ")})`
                            : "Adapter Required"}
                        </Badge>
                        <Badge variant="info">
                          {p.powerKw} kW {p.powerKw >= 25 ? "DC Fast" : "AC"}
                        </Badge>
                        <Badge variant="gold">
                          Parking + Charger Included
                        </Badge>
                      </div>
                    </div>

                    <div className="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-[#E5E0D7]/70">
                      <div>
                        <span className="text-lg font-extrabold text-[#244B3C]">
                          ₹{p.ratePerKwh}/kWh
                        </span>
                        <span className="text-xs text-[#6F756F] ml-2">
                          + ₹{p.baseHourlyRate}/hr bay
                        </span>
                      </div>
                      <button
                        onClick={() => openPropertyCheckout(p, "PARK_CHARGE")}
                        className="px-4 py-2 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-bold transition"
                      >
                        Reserve Charger &amp; Bay →
                      </button>
                    </div>
                  </div>
                </div>
              );
            })}

            {chargingResults.length === 0 && (
              <div className="bg-[#FFFDF9] p-10 rounded-[16px] border border-[#E5E0D7] text-center space-y-2">
                <p className="font-bold text-sm text-[#292D2A]">
                  No EV charging stations match your current filters.
                </p>
                <p className="text-xs text-[#6F756F]">
                  Try enabling additional connectors or switching to All
                  Chargers.
                </p>
              </div>
            )}
          </div>
        </div>
      </div>
    </main>
  );
});

// --- src/pages/CheckoutPage.tsx ---

interface CheckoutPageProps {
  selectedProperty: Property;
  holdSecondsLeft: number;
  checkoutMode: BookingMode;
  setCheckoutMode: (mode: BookingMode) => void;
  checkoutDuration: number;
  setCheckoutDuration: (hrs: number) => void;
  checkoutKwh: number;
  setCheckoutKwh: (kwh: number) => void;
  eventSurgeEnabled: boolean;
  pricing: PricingBreakdown;
  paymentMethod: PaymentMethod;
  setPaymentMethod: (method: PaymentMethod) => void;
  isPaying: boolean;
  onConfirmPayment: () => void;
}

const CheckoutPage = React.memo(function CheckoutPage({
  selectedProperty,
  holdSecondsLeft,
  checkoutMode,
  setCheckoutMode,
  checkoutDuration,
  setCheckoutDuration,
  checkoutKwh,
  setCheckoutKwh,
  eventSurgeEnabled,
  pricing,
  paymentMethod,
  setPaymentMethod,
  isPaying,
  onConfirmPayment,
}: CheckoutPageProps) {
  return (
    <main className="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 lg:px-7 py-6">
      <div className="grid lg:grid-cols-12 gap-6 items-start">
        <div className="lg:col-span-7 space-y-5">
          <div className="bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] space-y-4">
            <img
              src={selectedProperty.image}
              alt={selectedProperty.name}
              className="w-full h-64 object-cover rounded-[12px]"
            />
            <div className="flex flex-wrap items-start justify-between gap-3">
              <div>
                <div className="flex items-center gap-2">
                  <h1 className="text-xl font-extrabold text-[#292D2A]">
                    {selectedProperty.name}
                  </h1>
                  <Badge variant="success">Verified Host</Badge>
                </div>
                <p className="text-xs text-[#6F756F] mt-1">
                  {selectedProperty.address}
                </p>
              </div>
              <div className="text-right">
                <p className="text-xs font-bold text-[#6F756F]">
                  Charge-Confidence
                </p>
                <p className="text-xl font-extrabold text-[#244B3C]">
                  {selectedProperty.chargeConfidence}%
                </p>
              </div>
            </div>

            <div className="grid sm:grid-cols-3 gap-3 text-xs">
              <div className="p-3 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <p className="text-[#6F756F]">Connectors</p>
                <p className="font-bold text-[#292D2A] mt-0.5">
                  {selectedProperty.hasCharging
                    ? selectedProperty.connectors.join(" · ")
                    : "Parking Only"}
                </p>
              </div>
              <div className="p-3 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <p className="text-[#6F756F]">Rated Power</p>
                <p className="font-bold text-[#292D2A] mt-0.5">
                  {selectedProperty.hasCharging
                    ? `Up to ${selectedProperty.powerKw} kW`
                    : "N/A"}
                </p>
              </div>
              <div className="p-3 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]">
                <p className="text-[#6F756F]">Solar Window</p>
                <p className="font-bold text-[#347A55] mt-0.5">
                  {selectedProperty.solarWindow}
                </p>
              </div>
            </div>

            <div className="p-3 rounded-[10px] bg-[#E9EFE6] text-xs text-[#244B3C] flex items-start gap-2">
              <Info className="w-4 h-4 shrink-0 mt-0.5" />
              <span>
                Actual charging power varies by vehicle BMS, battery state of
                charge, and site load. Charger telemetry in Phase 1 runs in
                Simulated OCPP 1.6J mode.
              </span>
            </div>
          </div>
        </div>

        <div className="lg:col-span-5 bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] shadow-sm space-y-4">
          <div className="flex items-center justify-between pb-3 border-b border-[#E5E0D7]">
            <div>
              <h2 className="text-base font-extrabold text-[#292D2A]">
                Book Your Slot
              </h2>
              <p className="text-[11px] text-[#6F756F]">
                Bay {selectedProperty.slots[0]?.code} locked atomically
              </p>
            </div>
            <Badge variant={holdSecondsLeft > 60 ? "warning" : "error"}>
              <Clock className="w-3 h-3" /> Hold{" "}
              {Math.floor(holdSecondsLeft / 60)}:
              {String(holdSecondsLeft % 60).padStart(2, "0")}
            </Badge>
          </div>

          <div className="grid grid-cols-2 gap-2">
            {selectedProperty.hasCharging && (
              <button
                onClick={() => setCheckoutMode("PARK_CHARGE")}
                className={`py-2 rounded-[8px] text-xs font-bold border transition ${
                  checkoutMode === "PARK_CHARGE"
                    ? "bg-[#244B3C] text-white border-[#244B3C]"
                    : "bg-[#F6F2E9] text-[#292D2A] border-[#E5E0D7]"
                }`}
              >
                Park + Charge
              </button>
            )}
            <button
              onClick={() => setCheckoutMode("PARK_ONLY")}
              className={`${
                selectedProperty.hasCharging ? "" : "col-span-2"
              } py-2 rounded-[8px] text-xs font-bold border transition ${
                checkoutMode === "PARK_ONLY"
                  ? "bg-[#244B3C] text-white border-[#244B3C]"
                  : "bg-[#F6F2E9] text-[#292D2A] border-[#E5E0D7]"
              }`}
            >
              Parking Only
            </button>
          </div>

          <div className="grid grid-cols-2 gap-3 text-xs">
            <div>
              <label className="font-bold text-[#6F756F] block mb-1">
                Duration (Hours)
              </label>
              <select
                value={checkoutDuration}
                onChange={(e) => setCheckoutDuration(Number(e.target.value))}
                className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7] font-bold"
              >
                {[1, 2, 3, 4, 6, 8].map((h) => (
                  <option key={h} value={h}>
                    {h} Hour{h > 1 ? "s" : ""}
                  </option>
                ))}
              </select>
            </div>
            {checkoutMode === "PARK_CHARGE" && (
              <div>
                <label className="font-bold text-[#6F756F] block mb-1">
                  Est. Energy (kWh)
                </label>
                <select
                  value={checkoutKwh}
                  onChange={(e) => setCheckoutKwh(Number(e.target.value))}
                  className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7] font-bold"
                >
                  {[5, 10, 15, 20, 30].map((k) => (
                    <option key={k} value={k}>
                      {k} kWh
                    </option>
                  ))}
                </select>
              </div>
            )}
          </div>

          <div className="p-3.5 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-2 text-xs">
            <div className="flex justify-between">
              <span className="text-[#6F756F]">
                Parking ({checkoutDuration}h{" "}
                {eventSurgeEnabled ? "· 1.15x AI Peak" : ""})
              </span>
              <span className="font-bold">₹{pricing.parkingCharge}</span>
            </div>
            {checkoutMode === "PARK_CHARGE" && (
              <div className="flex justify-between">
                <span className="text-[#6F756F]">
                  Charging Est. ({checkoutKwh} kWh @ ₹
                  {selectedProperty.ratePerKwh})
                </span>
                <span className="font-bold">₹{pricing.chargingEst}</span>
              </div>
            )}
            <div className="flex justify-between">
              <span className="text-[#6F756F]">
                Platform &amp; Convenience Fee
              </span>
              <span className="font-bold">
                ₹{pricing.platformFee + pricing.convenienceFee}
              </span>
            </div>
            <div className="flex justify-between">
              <span className="text-[#6F756F]">GST (18%)</span>
              <span className="font-bold">₹{pricing.gstAmount}</span>
            </div>
            <div className="flex justify-between pt-2 border-t border-[#E5E0D7] text-sm font-extrabold text-[#292D2A]">
              <span>Total Payable</span>
              <span>₹{pricing.grandTotal}</span>
            </div>
          </div>

          <div className="space-y-2">
            <div className="flex items-center justify-between">
              <p className="text-xs font-bold text-[#292D2A]">Payment Method</p>
              <Badge variant="warning">RAZORPAY SANDBOX</Badge>
            </div>
            <div className="grid grid-cols-2 gap-2">
              {(
                [
                  { id: "UPI", label: "UPI / GPay", icon: Smartphone },
                  { id: "CARD", label: "Card", icon: CreditCard },
                  { id: "NETBANK", label: "Net Banking", icon: Landmark },
                  { id: "WALLET", label: "Wallets", icon: Wallet },
                ] as const
              ).map((m) => (
                <button
                  key={m.id}
                  onClick={() => setPaymentMethod(m.id)}
                  className={`flex items-center gap-2 px-3 py-2 rounded-[8px] border text-xs font-bold transition ${
                    paymentMethod === m.id
                      ? "bg-[#E9EFE6] border-[#244B3C] text-[#244B3C]"
                      : "bg-[#FFFDF9] border-[#E5E0D7] text-[#6F756F]"
                  }`}
                >
                  <m.icon className="w-3.5 h-3.5" />
                  <span>{m.label}</span>
                </button>
              ))}
            </div>
          </div>

          <button
            onClick={onConfirmPayment}
            disabled={isPaying}
            className="w-full py-3 rounded-[10px] bg-[#244B3C] hover:bg-[#19382F] text-white text-sm font-extrabold transition disabled:opacity-60"
          >
            {isPaying
              ? "Verifying Razorpay Sandbox..."
              : `Pay ₹${pricing.grandTotal} & Lock Bay →`}
          </button>
        </div>
      </div>
    </main>
  );
});

// --- src/pages/QrSessionPage.tsx ---

interface QrSessionPageProps {
  activeBooking: Booking;
  onSimulateQrScan: () => void;
  onDownloadPass: (booking: Booking) => void;
  onReportBlockedBay: (booking: Booking) => void;
  onStartCharging: (booking: Booking) => void;
  onStopCharging: (booking: Booking, deliveredKwh: number) => void;
  onRequireGateScan: () => void;
}

const QrSessionPage = React.memo(function QrSessionPage({
  activeBooking,
  onSimulateQrScan,
  onDownloadPass,
  onReportBlockedBay,
  onStartCharging,
  onStopCharging,
  onRequireGateScan,
}: QrSessionPageProps) {
  return (
    <main className="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 lg:px-7 py-6 space-y-6">
      <div className="grid md:grid-cols-2 gap-6 items-stretch">
        <div className="bg-[#FFFDF9] p-6 rounded-[18px] border border-[#E5E0D7] shadow-sm flex flex-col justify-between space-y-5">
          <div className="text-center space-y-2">
            <div className="w-11 h-11 rounded-full bg-[#E9EFE6] text-[#347A55] mx-auto flex items-center justify-center">
              <CheckCircle2 className="w-6 h-6" />
            </div>
            <h1 className="text-xl font-extrabold text-[#292D2A]">
              Signed QR Access Pass
            </h1>
            <p className="text-xs text-[#6F756F]">
              {activeBooking.propertyName} · Bay {activeBooking.slotCode}
            </p>
            <div className="flex justify-center gap-2 pt-1">
              <Badge variant="success">{activeBooking.status}</Badge>
              <Badge variant="info">HMAC-SHA256 Signed</Badge>
            </div>
          </div>

          <div className="mx-auto p-4 rounded-[14px] bg-[#F6F2E9] border border-[#E5E0D7] text-center space-y-2">
            <div className="w-36 h-36 mx-auto bg-white p-3 rounded-[10px] border border-[#E5E0D7] flex items-center justify-center">
              <QrCode className="w-28 h-28 text-[#19382F]" />
            </div>
            <p className="text-xs font-extrabold text-[#292D2A] font-mono">
              {activeBooking.ref}
            </p>
            <p className="text-[10px] text-[#6F756F] font-mono break-all max-w-[220px]">
              {activeBooking.qrSignature.slice(0, 28)}...
            </p>
          </div>

          <div className="space-y-2.5">
            <button
              onClick={onSimulateQrScan}
              className="w-full py-2.5 rounded-[10px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-bold transition"
            >
              {activeBooking.qrUsedAt
                ? `Gate Verified at ${activeBooking.qrUsedAt}`
                : "Simulate Gate QR Scan (Check-In)"}
            </button>
            <div className="grid grid-cols-2 gap-2">
              <button
                onClick={() => onDownloadPass(activeBooking)}
                className="py-2 rounded-[8px] border border-[#E5E0D7] text-xs font-bold text-[#292D2A] flex items-center justify-center gap-1.5 hover:bg-[#F6F2E9]"
              >
                <Download className="w-3.5 h-3.5" /> Download Pass
              </button>
              <button
                onClick={() => onReportBlockedBay(activeBooking)}
                className="py-2 rounded-[8px] border border-[#B84A43]/40 text-xs font-bold text-[#B84A43] hover:bg-[#FBECEB]"
              >
                Report Blocked Bay
              </button>
            </div>
          </div>
        </div>

        {/* Isolated OCPP telemetry state keyed by activeBooking.id */}
        <OcppChargingCard
          key={activeBooking.id}
          booking={activeBooking}
          onStartCharging={onStartCharging}
          onStopCharging={onStopCharging}
          onRequireGateScan={onRequireGateScan}
        />
      </div>
    </main>
  );
});

// --- src/pages/HostPortalPage.tsx ---

interface HostPortalPageProps {
  hostTab: HostTab;
  hostPayoutHold: boolean;
  hostPropName: string;
  setHostPropName: (name: string) => void;
  hostPropType: HostType;
  setHostPropType: (type: HostType) => void;
  hostLocality: string;
  setHostLocality: (loc: string) => void;
  hostRate: number | string;
  setHostRate: (rate: string) => void;
  hostKwhRate: number | string;
  setHostKwhRate: (rate: string) => void;
  hostPhotoPreset: "CLEAR" | "BLURRY";
  setHostPhotoPreset: (preset: "CLEAR" | "BLURRY") => void;
  aiCheckResult: AiCheckResult | null;
  onRunAiPhotoCheck: () => void;
  onSubmitHostProperty: (e: React.FormEvent) => void;
  eventSurgeEnabled: boolean;
  setEventSurgeEnabled: (enabled: boolean) => void;
}

const HostPortalPage = React.memo(function HostPortalPage({
  hostTab,
  hostPayoutHold,
  hostPropName,
  setHostPropName,
  hostPropType,
  setHostPropType,
  hostLocality,
  setHostLocality,
  hostRate,
  setHostRate,
  hostKwhRate,
  setHostKwhRate,
  hostPhotoPreset,
  setHostPhotoPreset,
  aiCheckResult,
  onRunAiPhotoCheck,
  onSubmitHostProperty,
  eventSurgeEnabled,
  setEventSurgeEnabled,
}: HostPortalPageProps) {
  return (
    <main className="flex-1 p-5 sm:p-7 max-w-6xl w-full mx-auto space-y-6">
      <div className="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h1 className="text-2xl font-extrabold text-[#292D2A]">
            Commercial Host Portal
          </h1>
          <p className="text-xs text-[#6F756F]">
            Baner Executive Suites &amp; EV Hub ·{" "}
            {hostPayoutHold
              ? "First-Booking Payout Hold Active"
              : "Payouts Active"}
          </p>
        </div>
        <Badge variant={hostPayoutHold ? "warning" : "success"}>
          {hostPayoutHold
            ? "Payout Hold Active (Anti-Fraud)"
            : "Verified Settlement"}
        </Badge>
      </div>

      {hostTab === "DASHBOARD" && (
        <div className="space-y-6">
          <div className="grid sm:grid-cols-3 gap-4">
            {[
              {
                label: "Total Bookings",
                val: "248",
                delta: "+12% vs last 30d",
              },
              {
                label: "Net Host Revenue",
                val: "₹48,750",
                delta: "+18% idle-bay yield",
              },
              {
                label: "Daytime Occupancy",
                val: "78%",
                delta: "+9% solar window",
              },
            ].map((kpi, i) => (
              <div
                key={i}
                className="bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] shadow-sm"
              >
                <p className="text-xs font-bold text-[#6F756F]">{kpi.label}</p>
                <p className="text-2xl font-extrabold text-[#292D2A] mt-1">
                  {kpi.val}
                </p>
                <p className="text-xs font-bold text-[#347A55] mt-1">
                  ↑ {kpi.delta}
                </p>
              </div>
            ))}
          </div>

          <div className="bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] space-y-3">
            <div className="flex items-center justify-between">
              <h2 className="text-sm font-extrabold text-[#292D2A]">
                Bookings Trend (Demo Pilot Data)
              </h2>
              <Badge variant="default">Last 30 Days</Badge>
            </div>
            <svg className="w-full h-44" viewBox="0 0 600 160">
              <path
                d="M20,130 L100,112 L180,118 L260,86 L340,94 L420,58 L500,64 L580,26"
                fill="none"
                stroke="#1C8C5A"
                strokeWidth="3.5"
                strokeLinecap="round"
              />
              {[
                [20, 130],
                [100, 112],
                [180, 118],
                [260, 86],
                [340, 94],
                [420, 58],
                [500, 64],
                [580, 26],
              ].map(([x, y], idx) => (
                <circle key={idx} cx={x} cy={y} r="4.5" fill="#244B3C" />
              ))}
            </svg>
          </div>
        </div>
      )}

      {hostTab === "ONBOARD" && (
        <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] max-w-2xl space-y-5">
          <div>
            <h2 className="text-base font-extrabold text-[#292D2A]">
              Onboard Commercial Property + Mock AI Photo Verification
            </h2>
            <p className="text-xs text-[#6F756F]">
              Submitted properties enter the Admin KYC Verification Queue before
              going live.
            </p>
          </div>
          <form onSubmit={onSubmitHostProperty} className="space-y-4 text-xs">
            <div className="grid sm:grid-cols-2 gap-3">
              <div>
                <label className="font-bold block mb-1">Property Name</label>
                <input
                  required
                  value={hostPropName}
                  onChange={(e) => setHostPropName(e.target.value)}
                  placeholder="e.g., Aundh Business Plaza EV Deck"
                  className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
              </div>
              <div>
                <label className="font-bold block mb-1">Category</label>
                <select
                  value={hostPropType}
                  onChange={(e) => setHostPropType(e.target.value as HostType)}
                  className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7]"
                >
                  <option value="HOTEL">Hotel</option>
                  <option value="OFFICE">Office / IT Park</option>
                  <option value="HOSPITAL">Hospital</option>
                  <option value="MALL">Shopping Mall</option>
                </select>
              </div>
            </div>

            <div className="grid sm:grid-cols-3 gap-3">
              <div>
                <label className="font-bold block mb-1">Locality</label>
                <input
                  value={hostLocality}
                  onChange={(e) => setHostLocality(e.target.value)}
                  className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
              </div>
              <div>
                <label className="font-bold block mb-1">Parking ₹/hr</label>
                <input
                  type="number"
                  value={hostRate}
                  onChange={(e) => setHostRate(e.target.value)}
                  className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
              </div>
              <div>
                <label className="font-bold block mb-1">Charger ₹/kWh</label>
                <input
                  type="number"
                  value={hostKwhRate}
                  onChange={(e) => setHostKwhRate(e.target.value)}
                  className="w-full p-2.5 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
              </div>
            </div>

            <div className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-3">
              <div className="flex items-center justify-between">
                <span className="font-bold text-[#292D2A]">
                  AI Photo Verification (Mock Vision Adapter)
                </span>
                <div className="flex gap-2">
                  <button
                    type="button"
                    onClick={() => setHostPhotoPreset("CLEAR")}
                    className={`px-2.5 py-1 rounded text-[11px] font-bold ${
                      hostPhotoPreset === "CLEAR"
                        ? "bg-[#244B3C] text-white"
                        : "bg-white border border-[#E5E0D7]"
                    }`}
                  >
                    Sample Clear Photo
                  </button>
                  <button
                    type="button"
                    onClick={() => setHostPhotoPreset("BLURRY")}
                    className={`px-2.5 py-1 rounded text-[11px] font-bold ${
                      hostPhotoPreset === "BLURRY"
                        ? "bg-[#B84A43] text-white"
                        : "bg-white border border-[#E5E0D7]"
                    }`}
                  >
                    Sample Blurry Photo
                  </button>
                </div>
              </div>

              <button
                type="button"
                onClick={onRunAiPhotoCheck}
                className="px-4 py-2 rounded-[8px] bg-[#19382F] text-white font-bold flex items-center gap-1.5"
              >
                <Sparkles className="w-3.5 h-3.5 text-[#E6BC73]" />
                Run AI Photo Check
              </button>

              {aiCheckResult && (
                <div
                  className={`p-3 rounded-[10px] border ${
                    aiCheckResult.passed
                      ? "bg-[#E9EFE6] border-[#347A55]/40 text-[#244B3C]"
                      : "bg-[#FBECEB] border-[#B84A43]/40 text-[#B84A43]"
                  }`}
                >
                  <p className="font-bold">
                    AI Quality Score: {aiCheckResult.score}/100
                  </p>
                  <p className="mt-0.5">{aiCheckResult.note}</p>
                  <div className="flex flex-wrap gap-1.5 mt-2">
                    {aiCheckResult.flags.map((f) => (
                      <span
                        key={f}
                        className="px-2 py-0.5 rounded bg-white/80 font-mono text-[10px] font-bold"
                      >
                        {f}
                      </span>
                    ))}
                  </div>
                </div>
              )}
            </div>

            <button
              type="submit"
              className="px-5 py-2.5 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white font-bold"
            >
              Submit Property to Admin Queue
            </button>
          </form>
        </div>
      )}

      {hostTab === "PRICING" && (
        <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] max-w-2xl space-y-4 text-xs">
          <h2 className="text-base font-extrabold text-[#292D2A]">
            AI Dynamic Pricing &amp; Complementary-Hours Matching
          </h2>
          <label className="flex items-center justify-between p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7]">
            <div>
              <p className="font-bold text-[#292D2A]">
                Pune Peak &amp; Event Surge Multiplier (1.15x)
              </p>
              <p className="text-[#6F756F]">
                Transparent rule-based adjustment during 17:00–21:00 or Balewadi
                Stadium events.
              </p>
            </div>
            <input
              type="checkbox"
              checked={eventSurgeEnabled}
              onChange={(e) => setEventSurgeEnabled(e.target.checked)}
              className="accent-[#244B3C] w-4 h-4"
            />
          </label>
          <div className="p-4 rounded-[12px] bg-[#E9EFE6] border border-[#A8B7A0]/50 space-y-1">
            <p className="font-bold text-[#244B3C]">
              Complementary-Hours Recommendation
            </p>
            <p className="text-[#292D2A]">
              Your Hotel bays are 65% idle from 09:00–18:00. Paired with nearby
              Hinjewadi IT Park night surplus (20:00–08:00) for 24-hour
              corridor coverage.
            </p>
          </div>
        </div>
      )}
    </main>
  );
});

// --- src/pages/AdminConsolePage.tsx ---

interface AdminConsolePageProps {
  currentUser: User | null;
  adminTab: AdminTab;
  hostPayoutHold: boolean;
  onTogglePayoutHold: () => void;
  properties: Property[];
  pendingVerifications: PendingVerification[];
  bookings: Booking[];
  auditLogs: AuditEntry[];
  onAdminVerifyDecision: (
    item: PendingVerification,
    decision: "APPROVE" | "REJECT"
  ) => void;
  societySubmissions: SocietySubmission[];
  selectedSocietyReviewId: string;
  setSelectedSocietyReviewId: (id: string) => void;
  managerChecklist: ManagerChecklist;
  setManagerChecklist: React.Dispatch<React.SetStateAction<ManagerChecklist>>;
  selectedActionReason: string;
  setSelectedActionReason: (reason: string) => void;
  managerDecisionNote: string;
  setManagerDecisionNote: (note: string) => void;
  onSocietyManagerDecision: (
    submission: SocietySubmission,
    decision: "VERIFIED" | "ACTION_REQUIRED" | "REJECTED"
  ) => void;
  auditIntegrityStatus: "VERIFIED" | "TAMPERED" | null;
  onVerifyAuditChain: () => void;
}

const AdminConsolePage = React.memo(function AdminConsolePage({
  currentUser,
  adminTab,
  hostPayoutHold,
  onTogglePayoutHold,
  properties,
  pendingVerifications,
  bookings,
  auditLogs,
  onAdminVerifyDecision,
  societySubmissions,
  selectedSocietyReviewId,
  setSelectedSocietyReviewId,
  managerChecklist,
  setManagerChecklist,
  selectedActionReason,
  setSelectedActionReason,
  managerDecisionNote,
  setManagerDecisionNote,
  onSocietyManagerDecision,
  auditIntegrityStatus,
  onVerifyAuditChain,
}: AdminConsolePageProps) {
  const activeSub =
    societySubmissions.find((s) => s.id === selectedSocietyReviewId) ||
    societySubmissions[0];
  const allChecked =
    managerChecklist.idMatchesName &&
    managerChecklist.photoLegible &&
    managerChecklist.plateMatchesRc &&
    managerChecklist.vehicleGenuine;

  return (
    <main className="flex-1 p-5 sm:p-7 max-w-6xl w-full mx-auto space-y-6">
      <div className="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h1 className="text-2xl font-extrabold text-[#292D2A]">
            Platform Admin Console
          </h1>
          <p className="text-xs text-[#6F756F]">
            Pune Pilot Operations · KYC Governance &amp; DPDP Audit Chain
          </p>
        </div>
        <button
          onClick={onTogglePayoutHold}
          className="px-3.5 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
        >
          {hostPayoutHold
            ? "Release Demo Host Payout Hold"
            : "Re-Enable Payout Hold"}
        </button>
      </div>

      {adminTab === "DASHBOARD" && (
        <div className="space-y-6">
          <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
            {[
              { label: "Verified Hubs", val: properties.length },
              {
                label: "Pending KYC",
                val: pendingVerifications.length,
              },
              { label: "Total Bookings", val: bookings.length },
              { label: "Audit Chain Rows", val: auditLogs.length },
            ].map((m, i) => (
              <div
                key={i}
                className="bg-[#FFFDF9] p-4 rounded-[14px] border border-[#E5E0D7]"
              >
                <p className="text-xs font-bold text-[#6F756F]">{m.label}</p>
                <p className="text-2xl font-extrabold text-[#292D2A] mt-1">
                  {m.val}
                </p>
              </div>
            ))}
          </div>

          <div className="bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] space-y-3">
            <h2 className="text-sm font-extrabold text-[#292D2A]">
              Platform Booking Trends (Pilot Bar Chart)
            </h2>
            <div className="h-40 flex items-end gap-3 pt-4">
              {[38, 52, 46, 68, 62, 79, 74, 92].map((h, i) => (
                <div
                  key={i}
                  className="flex-1 flex flex-col items-center gap-1.5"
                >
                  <div
                    style={{ height: `${h}%` }}
                    className="w-full max-w-[36px] rounded-t-[6px] bg-[#244B3C]"
                  />
                  <span className="text-[10px] font-bold text-[#6F756F]">
                    W{i + 1}
                  </span>
                </div>
              ))}
            </div>
          </div>
        </div>
      )}

      {adminTab === "VERIFICATIONS" && (
        <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-4">
          <h2 className="text-base font-extrabold text-[#292D2A]">
            Host &amp; Property Verification Queue (
            {pendingVerifications.length})
          </h2>
          {pendingVerifications.length === 0 ? (
            <p className="text-xs text-[#6F756F]">
              All submitted commercial properties have been reviewed. Submit a
              new property from the Host Portal to test live approval.
            </p>
          ) : (
            <div className="space-y-3">
              {pendingVerifications.map((item) => (
                <div
                  key={item.id}
                  className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] flex flex-col sm:flex-row sm:items-center justify-between gap-4"
                >
                  <div className="flex items-center gap-3">
                    <img
                      src={item.image}
                      alt=""
                      className="w-16 h-14 rounded-[10px] object-cover"
                    />
                    <div>
                      <p className="text-sm font-bold text-[#292D2A]">
                        {item.propertyName}
                      </p>
                      <p className="text-xs text-[#6F756F]">
                        {item.hostName} · {item.locality} · AI Score{" "}
                        {item.aiScore}/100
                      </p>
                    </div>
                  </div>
                  <div className="flex items-center gap-2">
                    <button
                      onClick={() => onAdminVerifyDecision(item, "APPROVE")}
                      className="px-3.5 py-2 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
                    >
                      Approve &amp; Publish
                    </button>
                    <button
                      onClick={() => onAdminVerifyDecision(item, "REJECT")}
                      className="px-3.5 py-2 rounded-[8px] border border-[#B84A43] text-[#B84A43] text-xs font-bold"
                    >
                      Reject
                    </button>
                  </div>
                </div>
              ))}
            </div>
          )}
        </div>
      )}

      {adminTab === "SOCIETY_QUEUE" && (
        <div className="space-y-5">
          <div className="grid lg:grid-cols-12 gap-5 items-start">
            <div className="lg:col-span-4 bg-[#FFFDF9] p-4 rounded-[16px] border border-[#E5E0D7] space-y-3">
              <div className="flex items-center justify-between">
                <h2 className="text-sm font-extrabold text-[#292D2A]">
                  Society Entry Queue ({societySubmissions.length})
                </h2>
                <Badge variant="info">RBAC Scoped</Badge>
              </div>
              <div className="space-y-2">
                {societySubmissions.map((sub) => (
                  <button
                    key={sub.id}
                    onClick={() => setSelectedSocietyReviewId(sub.id)}
                    className={`w-full text-left p-3 rounded-[12px] border transition ${
                      selectedSocietyReviewId === sub.id
                        ? "bg-[#E9EFE6] border-[#244B3C]"
                        : "bg-[#F6F2E9] border-[#E5E0D7] hover:border-[#A8B7A0]"
                    }`}
                  >
                    <div className="flex items-center justify-between gap-2">
                      <span className="text-xs font-extrabold text-[#292D2A] truncate">
                        {sub.applicantName}
                      </span>
                      <Badge
                        variant={
                          sub.status === "VERIFIED"
                            ? "success"
                            : sub.status === "REJECTED"
                            ? "error"
                            : sub.status === "ACTION_REQUIRED"
                            ? "warning"
                            : "info"
                        }
                      >
                        {sub.status}
                      </Badge>
                    </div>
                    <p className="text-[11px] text-[#6F756F] font-mono mt-1">
                      {sub.regNumber} · {sub.makeAndModel}
                    </p>
                    <p className="text-[10px] text-[#6F756F] mt-0.5">
                      {sub.submittedAt} · API Pre-Check: {sub.apiMatchScore}%
                    </p>
                  </button>
                ))}
              </div>
            </div>

            {activeSub && (
              <div className="lg:col-span-8 bg-[#FFFDF9] p-5 rounded-[16px] border border-[#E5E0D7] space-y-5">
                <div className="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-[#E5E0D7]">
                  <div>
                    <h3 className="text-base font-extrabold text-[#292D2A]">
                      Side-by-Side Verification Workbench
                    </h3>
                    <p className="text-xs text-[#6F756F]">
                      Submission {activeSub.id} · Watermarked viewer (downloads
                      disabled)
                    </p>
                  </div>
                  <Badge variant="warning">
                    Auto-Purge Raw Docs 7d Post-Approval
                  </Badge>
                </div>

                <div className="grid sm:grid-cols-2 gap-4 text-xs">
                  <div className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-2.5">
                    <div className="flex items-center justify-between">
                      <span className="font-extrabold text-[#244B3C] flex items-center gap-1.5">
                        <UserCheck className="w-4 h-4" /> Identity Record
                      </span>
                      <Badge variant="success">OTP Verified</Badge>
                    </div>
                    <p>
                      <span className="text-[#6F756F]">Legal Name:</span>{" "}
                      <strong className="text-[#292D2A]">
                        {activeSub.applicantName}
                      </strong>
                    </p>
                    <p>
                      <span className="text-[#6F756F]">Mobile:</span>{" "}
                      <strong className="font-mono">
                        +91 {activeSub.mobile}
                      </strong>
                    </p>
                    <p>
                      <span className="text-[#6F756F]">Govt ID:</span>{" "}
                      <strong className="font-mono">
                        {activeSub.idType} (•••• {activeSub.idLast4})
                      </strong>
                    </p>
                    <div className="relative p-3 rounded-[10px] bg-[#19382F]/10 border border-dashed border-[#244B3C]/40 text-center select-none overflow-hidden">
                      <FileText className="w-6 h-6 text-[#244B3C] mx-auto mb-1" />
                      <p className="text-[11px] font-bold text-[#292D2A]">
                        Encrypted S3 Pre-Signed ID Preview
                      </p>
                      <p className="text-[9px] font-mono text-[#244B3C]/70 uppercase tracking-wider mt-1">
                        WATERMARK: FOR VERIFICATION ONLY ·{" "}
                        {currentUser?.id || "ADMIN"}
                      </p>
                    </div>
                  </div>

                  <div className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-2.5">
                    <div className="flex items-center justify-between">
                      <span className="font-extrabold text-[#244B3C] flex items-center gap-1.5">
                        <Car className="w-4 h-4" /> Vehicle &amp; RC Record
                      </span>
                      <Badge variant="default">
                        {activeSub.ownerRelationship}
                      </Badge>
                    </div>
                    <p>
                      <span className="text-[#6F756F]">Plate Number:</span>{" "}
                      <strong className="font-mono text-[#292D2A]">
                        {activeSub.regNumber}
                      </strong>
                    </p>
                    <p>
                      <span className="text-[#6F756F]">Vehicle:</span>{" "}
                      <strong>
                        {activeSub.makeAndModel} ({activeSub.vehicleColor})
                      </strong>
                    </p>
                    <p>
                      <span className="text-[#6F756F]">RC Owner:</span>{" "}
                      <strong>{activeSub.rcOwnerName}</strong>
                    </p>
                    <div className="relative p-3 rounded-[10px] bg-[#19382F]/10 border border-dashed border-[#244B3C]/40 text-center select-none overflow-hidden">
                      <Camera className="w-6 h-6 text-[#244B3C] mx-auto mb-1" />
                      <p className="text-[11px] font-bold text-[#292D2A]">
                        RC Document + Front Plate Photo
                      </p>
                      <p className="text-[9px] font-mono text-[#244B3C]/70 uppercase tracking-wider mt-1">
                        WATERMARK: PLATE MATCH {activeSub.apiMatchScore}% · NO
                        DOWNLOAD
                      </p>
                    </div>
                  </div>
                </div>

                <div className="p-4 rounded-[12px] bg-[#E9EFE6]/60 border border-[#A8B7A0]/60 space-y-2 text-xs">
                  <p className="font-extrabold text-[#244B3C]">
                    Mandatory Verification Checklist (Required to Approve)
                  </p>
                  {(
                    [
                      {
                        key: "idMatchesName",
                        label:
                          "Name on Government ID matches applicant legal name.",
                      },
                      {
                        key: "photoLegible",
                        label:
                          "ID document is legible and matches applicant selfie.",
                      },
                      {
                        key: "plateMatchesRc",
                        label:
                          "Licence plate in front photo matches RC and entered registration.",
                      },
                      {
                        key: "vehicleGenuine",
                        label:
                          "Vehicle make/model and owner relationship appear genuine.",
                      },
                    ] as const
                  ).map((chk) => (
                    <label
                      key={chk.key}
                      className="flex items-center gap-2 cursor-pointer text-[#292D2A]"
                    >
                      <input
                        type="checkbox"
                        checked={managerChecklist[chk.key]}
                        onChange={(e) =>
                          setManagerChecklist((prev) => ({
                            ...prev,
                            [chk.key]: e.target.checked,
                          }))
                        }
                        className="accent-[#244B3C] w-3.5 h-3.5"
                      />
                      <span>{chk.label}</span>
                    </label>
                  ))}
                </div>

                <div className="flex flex-col sm:flex-row gap-3 items-stretch sm:items-end justify-between pt-2 border-t border-[#E5E0D7]">
                  <div className="flex-1 grid sm:grid-cols-2 gap-2 text-xs">
                    <div>
                      <label className="font-bold text-[#6F756F] block mb-1">
                        Issue / Rejection Code
                      </label>
                      <select
                        value={selectedActionReason}
                        onChange={(e) => setSelectedActionReason(e.target.value)}
                        className="w-full p-2 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7] font-semibold"
                      >
                        <option value="ID_BLURRY">ID_BLURRY</option>
                        <option value="ID_EXPIRED">ID_EXPIRED</option>
                        <option value="RC_UNREADABLE">RC_UNREADABLE</option>
                        <option value="PLATE_NOT_VISIBLE">
                          PLATE_NOT_VISIBLE
                        </option>
                        <option value="OWNER_AUTHORISATION_NEEDED">
                          OWNER_AUTHORISATION_NEEDED
                        </option>
                        <option value="SUSPECTED_FORGERY">
                          SUSPECTED_FORGERY
                        </option>
                      </select>
                    </div>
                    <div>
                      <label className="font-bold text-[#6F756F] block mb-1">
                        Reviewer Note (Optional)
                      </label>
                      <input
                        type="text"
                        value={managerDecisionNote}
                        onChange={(e) => setManagerDecisionNote(e.target.value)}
                        placeholder="e.g., Re-upload clearer RC..."
                        className="w-full p-2 rounded-[8px] bg-[#F6F2E9] border border-[#E5E0D7]"
                      />
                    </div>
                  </div>

                  <div className="flex flex-wrap gap-2">
                    <button
                      onClick={() =>
                        onSocietyManagerDecision(activeSub, "VERIFIED")
                      }
                      disabled={!allChecked}
                      className="px-4 py-2 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-bold disabled:opacity-40 transition"
                    >
                      Approve (Verified)
                    </button>
                    <button
                      onClick={() =>
                        onSocietyManagerDecision(activeSub, "ACTION_REQUIRED")
                      }
                      className="px-3.5 py-2 rounded-[8px] bg-[#FDF3E3] border border-[#C77B45] text-[#B77932] text-xs font-bold"
                    >
                      Request Fix
                    </button>
                    <button
                      onClick={() =>
                        onSocietyManagerDecision(activeSub, "REJECTED")
                      }
                      className="px-3.5 py-2 rounded-[8px] border border-[#B84A43] text-[#B84A43] text-xs font-bold hover:bg-[#FBECEB]"
                    >
                      Reject
                    </button>
                  </div>
                </div>
              </div>
            )}
          </div>
        </div>
      )}

      {adminTab === "AUDIT" && (
        <div className="bg-[#FFFDF9] p-6 rounded-[16px] border border-[#E5E0D7] space-y-4">
          <div className="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h2 className="text-base font-extrabold text-[#292D2A]">
                Tamper-Evident DPDP Audit Log
              </h2>
              <p className="text-xs text-[#6F756F]">
                Append-only SHA-256 hash chain verifying every login, consent,
                booking, QR scan, and admin action.
              </p>
            </div>
            <button
              onClick={onVerifyAuditChain}
              className="px-4 py-2 rounded-[8px] bg-[#19382F] text-white text-xs font-bold flex items-center gap-1.5"
            >
              <RefreshCw className="w-3.5 h-3.5 text-[#E6BC73]" />
              Verify Hash Chain
            </button>
          </div>

          {auditIntegrityStatus && (
            <div className="p-3 rounded-[10px] bg-[#E9EFE6] text-xs font-bold text-[#244B3C] flex items-center gap-2">
              <CheckCircle2 className="w-4 h-4 text-[#347A55]" />
              Integrity Check: {auditIntegrityStatus} ({auditLogs.length} linked
              entries)
            </div>
          )}

          <div className="overflow-x-auto">
            <table className="w-full text-left text-xs">
              <thead>
                <tr className="border-b border-[#E5E0D7] text-[#6F756F]">
                  <th className="py-2 pr-3">#</th>
                  <th className="py-2 pr-3">Action</th>
                  <th className="py-2 pr-3">Actor</th>
                  <th className="py-2 pr-3">Details</th>
                  <th className="py-2">Entry Hash</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-[#E5E0D7]/60">
                {[...auditLogs].reverse().map((row) => (
                  <tr key={row.seq}>
                    <td className="py-2.5 pr-3 font-mono font-bold">
                      {row.seq}
                    </td>
                    <td className="py-2.5 pr-3">
                      <Badge variant="default">{row.action}</Badge>
                    </td>
                    <td className="py-2.5 pr-3 font-mono text-[#6F756F]">
                      {row.actor}
                    </td>
                    <td className="py-2.5 pr-3 text-[#292D2A]">
                      {row.details}
                    </td>
                    <td className="py-2.5 font-mono text-[10px] text-[#244B3C]">
                      {row.entryHash.slice(0, 16)}…
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>
      )}
    </main>
  );
});

// --- src/pages/SocietyVerificationPage.tsx ---

interface SocietyVerificationPageProps {
  currentUser: User | null;
  societyStep: number;
  setSocietyStep: (step: number) => void;
  societyVerifStatus: SocietyVerificationStatus;
  setSocietyVerifStatus: React.Dispatch<
    React.SetStateAction<SocietyVerificationStatus>
  >;
  societyConsentChecked: boolean;
  setSocietyConsentChecked: (checked: boolean) => void;
  showPrivacyDrawer: boolean;
  setShowPrivacyDrawer: React.Dispatch<React.SetStateAction<boolean>>;
  societyForm: SocietyFormState;
  setSocietyForm: React.Dispatch<React.SetStateAction<SocietyFormState>>;
  societyErrors: Record<string, string | undefined>;
  setSocietyErrors: React.Dispatch<
    React.SetStateAction<Record<string, string | undefined>>
  >;
  societyFlaggedReasons: string[];
  validateSocietyIdentityStep: () => boolean;
  validateSocietyVehicleStep: () => boolean;
  handleSocietyFileAttach: (
    field: keyof Pick<
      SocietyFormState,
      | "idFrontFile"
      | "idBackFile"
      | "addressProofFile"
      | "selfieFile"
      | "rcDocFile"
      | "vehiclePhotoFile"
    >,
    event: React.ChangeEvent<HTMLInputElement>
  ) => void;
  handleSubmitSocietyVerification: () => void;
  setParkingDestinationSubmitted: (submitted: boolean) => void;
  navigateTo: (entry: HistoryEntry) => void;
  onDemoLogin: (role: UserRole) => void;
  appendAudit: (
    action: string,
    entityId: string,
    details: string,
    actorOverride?: string
  ) => void;
  showToast: (message: string, type?: "success" | "error") => void;
}

const SocietyVerificationPage = React.memo(
  function SocietyVerificationPage({
    currentUser,
    societyStep,
    setSocietyStep,
    societyVerifStatus,
    setSocietyVerifStatus,
    societyConsentChecked,
    setSocietyConsentChecked,
    showPrivacyDrawer,
    setShowPrivacyDrawer,
    societyForm,
    setSocietyForm,
    societyErrors,
    setSocietyErrors,
    societyFlaggedReasons,
    validateSocietyIdentityStep,
    validateSocietyVehicleStep,
    handleSocietyFileAttach,
    handleSubmitSocietyVerification,
    setParkingDestinationSubmitted,
    navigateTo,
    onDemoLogin,
    appendAudit,
    showToast,
  }: SocietyVerificationPageProps) {
    return (
      <main className="flex-1 p-5 sm:p-7 max-w-4xl w-full mx-auto space-y-6">
        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div className="flex items-center gap-2">
              <h1 className="text-2xl font-extrabold text-[#292D2A]">
                Society Entry Verification
              </h1>
              <Badge
                variant={
                  societyVerifStatus === "VERIFIED"
                    ? "success"
                    : societyVerifStatus === "PENDING_REVIEW"
                    ? "warning"
                    : societyVerifStatus === "ACTION_REQUIRED" ||
                      societyVerifStatus === "REJECTED"
                    ? "error"
                    : "default"
                }
              >
                {societyVerifStatus.replace("_", " ")}
              </Badge>
            </div>
            <p className="text-xs text-[#6F756F] mt-0.5">
              Two-part Identity &amp; Vehicle check to keep gated residential
              societies safe and accountable.
            </p>
          </div>
          <div className="flex items-center gap-1.5 text-[11px] font-bold">
            {[
              { num: 1, label: "Consent" },
              { num: 2, label: "Identity" },
              { num: 3, label: "Vehicle" },
              { num: 4, label: "Review" },
            ].map((s) => (
              <div
                key={s.num}
                className={`px-2.5 py-1 rounded-full border ${
                  societyStep === s.num
                    ? "bg-[#19382F] text-white border-[#19382F]"
                    : societyStep > s.num
                    ? "bg-[#E9EFE6] text-[#244B3C] border-[#A8B7A0]"
                    : "bg-[#FFFDF9] text-[#6F756F] border-[#E5E0D7]"
                }`}
              >
                {s.num}. {s.label}
              </div>
            ))}
          </div>
        </div>

        {societyStep === 1 && (
          <div className="bg-[#FFFDF9] p-6 sm:p-7 rounded-[18px] border border-[#E5E0D7] shadow-sm space-y-5">
            <div className="flex items-start gap-3.5">
              <div className="w-11 h-11 rounded-[12px] bg-[#E9EFE6] text-[#244B3C] flex items-center justify-center shrink-0">
                <ShieldCheck className="w-6 h-6" />
              </div>
              <div>
                <h2 className="text-lg font-extrabold text-[#292D2A]">
                  Verify once to unlock gated society entry
                </h2>
                <p className="text-xs text-[#6F756F] mt-1 leading-relaxed">
                  To prevent unauthorised entry and ensure accountability inside
                  residential societies, we verify your identity and vehicle
                  details once (~3 minutes) before issuing any gate QR pass.
                </p>
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-3 text-xs">
              {[
                {
                  icon: FileText,
                  title: "1. Government Photo ID",
                  desc: "Driving Licence (recommended), Passport, PAN, or Voter ID. Unmasked Aadhaar is never collected.",
                },
                {
                  icon: Smartphone,
                  title: "2. Mobile OTP Verification",
                  desc: "Confirms active contact details for gate security alerts.",
                },
                {
                  icon: Car,
                  title: "3. Vehicle Registration (RC)",
                  desc: "Matches plate number, make/model, and registered owner.",
                },
                {
                  icon: Camera,
                  title: "4. Front Vehicle Photo",
                  desc: "Clear photo showing your licence plate for gate guards.",
                },
              ].map((item, idx) => (
                <div
                  key={idx}
                  className="p-3.5 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] flex items-start gap-2.5"
                >
                  <item.icon className="w-4 h-4 text-[#244B3C] shrink-0 mt-0.5" />
                  <div>
                    <p className="font-bold text-[#292D2A]">{item.title}</p>
                    <p className="text-[#6F756F] mt-0.5">{item.desc}</p>
                  </div>
                </div>
              ))}
            </div>

            <div className="p-4 rounded-[12px] bg-[#E9EFE6]/70 border border-[#A8B7A0] space-y-2.5 text-xs">
              <label className="flex items-start gap-2.5 cursor-pointer">
                <input
                  type="checkbox"
                  checked={societyConsentChecked}
                  onChange={(e) => setSocietyConsentChecked(e.target.checked)}
                  className="mt-0.5 accent-[#244B3C] w-4 h-4 shrink-0"
                />
                <span className="text-[#292D2A] leading-relaxed">
                  <strong>Mandatory DPDP Consent:</strong> I consent to ParkVolt
                  collecting and verifying my government ID, address, and
                  vehicle RC solely for gated society entry security. Raw
                  documents are encrypted (AES-256-GCM) and{" "}
                  <strong>automatically deleted within 7 days of approval</strong>
                  .
                </span>
              </label>
              <button
                type="button"
                onClick={() => setShowPrivacyDrawer((v) => !v)}
                className="text-[11px] font-bold text-[#244B3C] hover:underline flex items-center gap-1 ml-6"
              >
                <Lock className="w-3 h-3" />
                {showPrivacyDrawer
                  ? "Hide data protection & retention details"
                  : "How we protect, restrict, and auto-delete your documents"}
              </button>
              {showPrivacyDrawer && (
                <div className="ml-6 p-3 rounded-[10px] bg-[#FFFDF9] border border-[#E5E0D7] text-[11px] text-[#6F756F] space-y-1">
                  <p>
                    • <strong>Security Guards:</strong> Never see your ID or RC
                    documents—only Verified status, first name, and plate.
                  </p>
                  <p>
                    • <strong>Society Managers:</strong> View watermarked
                    documents only while Pending Review; access revokes
                    immediately after decision.
                  </p>
                  <p>
                    • <strong>Auto-Purge:</strong> Raw images are hard-deleted 7
                    days after approval (30 days after rejection); only masked
                    last-4 digits and audit hashes remain.
                  </p>
                </div>
              )}
            </div>

            <div className="flex flex-wrap items-center justify-between gap-3 pt-2">
              <button
                type="button"
                onClick={() => {
                  navigateTo({
                    page: "CUSTOMER_DASHBOARD",
                    tab: "DASHBOARD",
                    label: "Dashboard",
                  });
                  showToast(
                    "Skipped for now. Society gate bookings remain locked until verified."
                  );
                }}
                className="px-4 py-2.5 rounded-[8px] border border-[#E5E0D7] text-xs font-bold text-[#6F756F] hover:bg-[#F6F2E9]"
              >
                Skip for now (Browse Only)
              </button>
              <button
                type="button"
                disabled={!societyConsentChecked}
                onClick={() => {
                  appendAudit(
                    "SOCIETY_DPDP_CONSENT",
                    currentUser?.id || "usr-aarav",
                    "User granted DPDP consent for Society Entry Verification (v1.0)"
                  );
                  setSocietyVerifStatus((s) =>
                    s === "NOT_STARTED" ? "DRAFT" : s
                  );
                  setSocietyStep(2);
                }}
                className="px-6 py-2.5 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-extrabold disabled:opacity-40 transition flex items-center gap-1.5"
              >
                Start Verification <ArrowRight className="w-4 h-4" />
              </button>
            </div>
          </div>
        )}

        {societyStep === 2 && (
          <div className="bg-[#FFFDF9] p-6 sm:p-7 rounded-[18px] border border-[#E5E0D7] shadow-sm space-y-5 text-xs">
            <div className="flex items-center justify-between border-b border-[#E5E0D7] pb-3">
              <div>
                <h2 className="text-base font-extrabold text-[#292D2A]">
                  Step 1 of 2: Identity Verification
                </h2>
                <p className="text-[#6F756F]">
                  Personal details, OTP-verified phone, and government photo ID.
                </p>
              </div>
              <Badge variant="info">AES-256-GCM Encrypted</Badge>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Full Legal Name (as on ID) *
                </label>
                <input
                  type="text"
                  value={societyForm.fullLegalName}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      fullLegalName: e.target.value,
                    }))
                  }
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
                {societyErrors.fullLegalName && (
                  <p className="text-[#B84A43] mt-1 font-semibold">
                    {societyErrors.fullLegalName}
                  </p>
                )}
              </div>

              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Mobile Number &amp; OTP Verification *
                </label>
                <div className="flex gap-2">
                  <input
                    type="tel"
                    maxLength={10}
                    value={societyForm.mobileNumber}
                    onChange={(e) =>
                      setSocietyForm((p) => ({
                        ...p,
                        mobileNumber: e.target.value.replace(/\D/g, ""),
                        otpVerified: false,
                      }))
                    }
                    placeholder="10-digit mobile"
                    className="flex-1 p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-mono"
                  />
                  <button
                    type="button"
                    onClick={() => {
                      if (!isValidIndianMobile(societyForm.mobileNumber)) {
                        setSocietyErrors((p) => ({
                          ...p,
                          mobileNumber:
                            "Enter a valid 10-digit Indian mobile number.",
                        }));
                        return;
                      }
                      setSocietyForm((p) => ({ ...p, otpSent: true }));
                      showToast("Demo OTP sent! Use code 123456 to verify.");
                    }}
                    className="px-3 py-2 rounded-[8px] bg-[#19382F] text-white font-bold shrink-0"
                  >
                    {societyForm.otpVerified ? "Verified ✓" : "Send OTP"}
                  </button>
                </div>
                {societyForm.otpSent && !societyForm.otpVerified && (
                  <div className="flex gap-2 mt-2">
                    <input
                      type="text"
                      maxLength={6}
                      value={societyForm.otpInput}
                      onChange={(e) =>
                        setSocietyForm((p) => ({
                          ...p,
                          otpInput: e.target.value,
                        }))
                      }
                      placeholder="Enter 6-digit OTP (123456)"
                      className="flex-1 p-2 rounded-[8px] bg-[#FFFDF9] border border-[#244B3C] font-mono"
                    />
                    <button
                      type="button"
                      onClick={() => {
                        if (societyForm.otpInput.trim().length === 6) {
                          setSocietyForm((p) => ({ ...p, otpVerified: true }));
                          setSocietyErrors((p) => ({ ...p, otp: undefined }));
                          showToast("Mobile number verified via OTP.");
                        } else {
                          showToast(
                            "Enter any 6 digits (e.g., 123456).",
                            "error"
                          );
                        }
                      }}
                      className="px-3 py-1.5 rounded-[8px] bg-[#244B3C] text-white font-bold"
                    >
                      Verify OTP
                    </button>
                  </div>
                )}
                {(societyErrors.mobileNumber || societyErrors.otp) && (
                  <p className="text-[#B84A43] mt-1 font-semibold">
                    {societyErrors.mobileNumber || societyErrors.otp}
                  </p>
                )}
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4 pt-2 border-t border-[#E5E0D7]">
              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Government ID Type *
                </label>
                <select
                  value={societyForm.idType}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      idType: e.target.value as GovtIdType,
                    }))
                  }
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-semibold"
                >
                  <option value="DRIVING_LICENCE">
                    Driving Licence (Recommended)
                  </option>
                  <option value="PASSPORT">Indian Passport</option>
                  <option value="VOTER_ID">Voter ID (EPIC)</option>
                  <option value="PAN">PAN Card</option>
                  <option value="MASKED_AADHAAR">
                    Masked Aadhaar (Last 4 Only)
                  </option>
                </select>
              </div>

              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  ID Number *
                </label>
                <input
                  type="text"
                  value={societyForm.idNumber}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      idNumber: e.target.value.toUpperCase(),
                    }))
                  }
                  placeholder="e.g., MH1220210049281"
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-mono"
                />
                {societyErrors.idNumber && (
                  <p className="text-[#B84A43] mt-1 font-semibold">
                    {societyErrors.idNumber}
                  </p>
                )}
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              <div className="p-3.5 rounded-[12px] bg-[#F6F2E9] border border-dashed border-[#A8B7A0] space-y-2">
                <div className="flex items-center justify-between">
                  <span className="font-bold text-[#292D2A]">
                    Upload ID Front (JPG/PNG/PDF, ≤5MB) *
                  </span>
                  <button
                    type="button"
                    onClick={() => {
                      setSocietyForm((p) => ({
                        ...p,
                        idFrontFile:
                          "driving_licence_front_sample.jpg (420 KB)",
                      }));
                      setSocietyErrors((p) => ({
                        ...p,
                        idFrontFile: undefined,
                      }));
                    }}
                    className="text-[11px] font-bold text-[#244B3C] hover:underline"
                  >
                    Use Sample
                  </button>
                </div>
                <label className="flex items-center justify-center gap-2 py-2.5 px-3 rounded-[8px] bg-[#FFFDF9] border border-[#E5E0D7] cursor-pointer hover:border-[#244B3C]">
                  <Upload className="w-4 h-4 text-[#244B3C]" />
                  <span className="truncate font-semibold text-[#292D2A]">
                    {societyForm.idFrontFile || "Choose file..."}
                  </span>
                  <input
                    type="file"
                    accept=".jpg,.jpeg,.png,.pdf"
                    onChange={(e) => handleSocietyFileAttach("idFrontFile", e)}
                    className="hidden"
                  />
                </label>
                {societyErrors.idFrontFile && (
                  <p className="text-[#B84A43] font-semibold">
                    {societyErrors.idFrontFile}
                  </p>
                )}
              </div>

              <div className="p-3.5 rounded-[12px] bg-[#F6F2E9] border border-dashed border-[#A8B7A0] space-y-2">
                <div className="flex items-center justify-between">
                  <span className="font-bold text-[#292D2A]">
                    Live Selfie / Liveness Photo (Recommended)
                  </span>
                  <button
                    type="button"
                    onClick={() =>
                      setSocietyForm((p) => ({
                        ...p,
                        selfieFile: "selfie_liveness_verified.jpg (280 KB)",
                      }))
                    }
                    className="text-[11px] font-bold text-[#244B3C] hover:underline"
                  >
                    Use Sample
                  </button>
                </div>
                <label className="flex items-center justify-center gap-2 py-2.5 px-3 rounded-[8px] bg-[#FFFDF9] border border-[#E5E0D7] cursor-pointer hover:border-[#244B3C]">
                  <Camera className="w-4 h-4 text-[#244B3C]" />
                  <span className="truncate font-semibold text-[#292D2A]">
                    {societyForm.selfieFile || "Capture or upload selfie..."}
                  </span>
                  <input
                    type="file"
                    accept=".jpg,.jpeg,.png"
                    onChange={(e) => handleSocietyFileAttach("selfieFile", e)}
                    className="hidden"
                  />
                </label>
              </div>
            </div>

            <div className="space-y-3 pt-2 border-t border-[#E5E0D7]">
              <div className="grid sm:grid-cols-3 gap-3">
                <div className="sm:col-span-2">
                  <label className="font-bold text-[#292D2A] block mb-1">
                    Current Residential Address *
                  </label>
                  <input
                    type="text"
                    value={societyForm.addressLine}
                    onChange={(e) =>
                      setSocietyForm((p) => ({
                        ...p,
                        addressLine: e.target.value,
                      }))
                    }
                    className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
                  />
                </div>
                <div>
                  <label className="font-bold text-[#292D2A] block mb-1">
                    Pincode *
                  </label>
                  <input
                    type="text"
                    maxLength={6}
                    value={societyForm.pincode}
                    onChange={(e) =>
                      setSocietyForm((p) => ({
                        ...p,
                        pincode: e.target.value.replace(/\D/g, ""),
                      }))
                    }
                    className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-mono"
                  />
                  {societyErrors.pincode && (
                    <p className="text-[#B84A43] mt-1 font-semibold">
                      {societyErrors.pincode}
                    </p>
                  )}
                </div>
              </div>

              <label className="flex items-center gap-2 cursor-pointer text-[#292D2A]">
                <input
                  type="checkbox"
                  checked={societyForm.sameAsIdAddress}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      sameAsIdAddress: e.target.checked,
                    }))
                  }
                  className="accent-[#244B3C]"
                />
                <span>
                  My uploaded Government ID includes my current address
                </span>
              </label>

              {!societyForm.sameAsIdAddress && (
                <div className="p-3 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] flex flex-wrap items-center justify-between gap-3">
                  <label className="flex items-center gap-2 cursor-pointer font-semibold text-[#292D2A]">
                    <Upload className="w-4 h-4 text-[#244B3C]" />
                    <span>
                      {societyForm.addressProofFile ||
                        "Upload Utility Bill / Rent Agreement (≤5MB) *"}
                    </span>
                    <input
                      type="file"
                      accept=".jpg,.jpeg,.png,.pdf"
                      onChange={(e) =>
                        handleSocietyFileAttach("addressProofFile", e)
                      }
                      className="hidden"
                    />
                  </label>
                  <button
                    type="button"
                    onClick={() => {
                      setSocietyForm((p) => ({
                        ...p,
                        addressProofFile:
                          "msedcl_electricity_bill_sample.pdf (310 KB)",
                      }));
                      setSocietyErrors((p) => ({
                        ...p,
                        addressProofFile: undefined,
                      }));
                    }}
                    className="text-[11px] font-bold text-[#244B3C] hover:underline"
                  >
                    Use Sample
                  </button>
                  {societyErrors.addressProofFile && (
                    <p className="w-full text-[#B84A43] font-semibold">
                      {societyErrors.addressProofFile}
                    </p>
                  )}
                </div>
              )}
            </div>

            <div className="flex items-center justify-between pt-3 border-t border-[#E5E0D7]">
              <button
                type="button"
                onClick={() => setSocietyStep(1)}
                className="px-4 py-2.5 rounded-[8px] border border-[#E5E0D7] text-xs font-bold text-[#292D2A] hover:bg-[#F6F2E9]"
              >
                ← Back
              </button>
              <button
                type="button"
                onClick={() => {
                  if (validateSocietyIdentityStep()) {
                    setSocietyStep(3);
                  }
                }}
                className="px-6 py-2.5 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-extrabold flex items-center gap-1.5 transition"
              >
                Continue to Vehicle Details <ArrowRight className="w-4 h-4" />
              </button>
            </div>
          </div>
        )}

        {societyStep === 3 && (
          <div className="bg-[#FFFDF9] p-6 sm:p-7 rounded-[18px] border border-[#E5E0D7] shadow-sm space-y-5 text-xs">
            <div className="flex items-center justify-between border-b border-[#E5E0D7] pb-3">
              <div>
                <h2 className="text-base font-extrabold text-[#292D2A]">
                  Step 2 of 2: Vehicle Verification
                </h2>
                <p className="text-[#6F756F]">
                  RTO registration details, RC document, and front licence-plate
                  photo.
                </p>
              </div>
              <Badge variant="info">VAHAN-Ready Schema</Badge>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Vehicle Registration Number *
                </label>
                <input
                  type="text"
                  value={societyForm.regNumber}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      regNumber: e.target.value.toUpperCase(),
                    }))
                  }
                  placeholder="e.g., MH12EV4821"
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-mono"
                />
                {societyErrors.regNumber && (
                  <p className="text-[#B84A43] mt-1 font-semibold">
                    {societyErrors.regNumber}
                  </p>
                )}
              </div>

              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Vehicle Category *
                </label>
                <select
                  value={societyForm.vehicleCategory}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      vehicleCategory: e.target.value,
                    }))
                  }
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-semibold"
                >
                  <option value="EV_CAR">Electric Car (EV)</option>
                  <option value="ICE_CAR">Petrol / Diesel Car</option>
                  <option value="TWO_WHEELER">Two-Wheeler</option>
                  <option value="COMMERCIAL_CAB">Commercial / Fleet</option>
                </select>
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Make &amp; Model *
                </label>
                <input
                  type="text"
                  value={societyForm.makeAndModel}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      makeAndModel: e.target.value,
                    }))
                  }
                  placeholder="e.g., Tata Nexon EV LR"
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
                {societyErrors.makeAndModel && (
                  <p className="text-[#B84A43] mt-1 font-semibold">
                    {societyErrors.makeAndModel}
                  </p>
                )}
              </div>

              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Vehicle Colour *
                </label>
                <input
                  type="text"
                  value={societyForm.vehicleColor}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      vehicleColor: e.target.value,
                    }))
                  }
                  placeholder="e.g., Signature Teal / White"
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4 pt-2 border-t border-[#E5E0D7]">
              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Registered Owner Name (as on RC) *
                </label>
                <input
                  type="text"
                  value={societyForm.rcOwnerName}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      rcOwnerName: e.target.value,
                    }))
                  }
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
                {societyErrors.rcOwnerName && (
                  <p className="text-[#B84A43] mt-1 font-semibold">
                    {societyErrors.rcOwnerName}
                  </p>
                )}
              </div>

              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Owner Relationship *
                </label>
                <select
                  value={societyForm.ownerRelationship}
                  onChange={(e) =>
                    setSocietyForm((p) => ({
                      ...p,
                      ownerRelationship: e.target.value as OwnerRelationship,
                    }))
                  }
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7] font-semibold"
                >
                  <option value="SELF">Self (Registered in my name)</option>
                  <option value="FAMILY">Spouse / Family Member</option>
                  <option value="COMPANY_LEASE">
                    Company / Leased Vehicle
                  </option>
                  <option value="OTHER">Friend / Authorised Driver</option>
                </select>
              </div>
            </div>

            {societyForm.ownerRelationship !== "SELF" && (
              <div>
                <label className="font-bold text-[#292D2A] block mb-1">
                  Authorisation Note (Optional for Non-Self Vehicles)
                </label>
                <input
                  type="text"
                  value={societyForm.authNote}
                  onChange={(e) =>
                    setSocietyForm((p) => ({ ...p, authNote: e.target.value }))
                  }
                  placeholder="e.g., Company leased vehicle assigned via HR letter"
                  className="w-full p-2.5 rounded-[10px] bg-[#F6F2E9] border border-[#E5E0D7]"
                />
              </div>
            )}

            <div className="grid sm:grid-cols-2 gap-4">
              <div className="p-3.5 rounded-[12px] bg-[#F6F2E9] border border-dashed border-[#A8B7A0] space-y-2">
                <div className="flex items-center justify-between">
                  <span className="font-bold text-[#292D2A]">
                    Registration Certificate (RC) *
                  </span>
                  <button
                    type="button"
                    onClick={() => {
                      setSocietyForm((p) => ({
                        ...p,
                        rcDocFile: "vehicle_rc_mh12ev4821_sample.pdf (390 KB)",
                      }));
                      setSocietyErrors((p) => ({
                        ...p,
                        rcDocFile: undefined,
                      }));
                    }}
                    className="text-[11px] font-bold text-[#244B3C] hover:underline"
                  >
                    Use Sample
                  </button>
                </div>
                <label className="flex items-center justify-center gap-2 py-2.5 px-3 rounded-[8px] bg-[#FFFDF9] border border-[#E5E0D7] cursor-pointer hover:border-[#244B3C]">
                  <FileText className="w-4 h-4 text-[#244B3C]" />
                  <span className="truncate font-semibold text-[#292D2A]">
                    {societyForm.rcDocFile || "Upload RC (PDF/JPG/PNG)..."}
                  </span>
                  <input
                    type="file"
                    accept=".jpg,.jpeg,.png,.pdf"
                    onChange={(e) => handleSocietyFileAttach("rcDocFile", e)}
                    className="hidden"
                  />
                </label>
                {societyErrors.rcDocFile && (
                  <p className="text-[#B84A43] font-semibold">
                    {societyErrors.rcDocFile}
                  </p>
                )}
              </div>

              <div className="p-3.5 rounded-[12px] bg-[#F6F2E9] border border-dashed border-[#A8B7A0] space-y-2">
                <div className="flex items-center justify-between">
                  <span className="font-bold text-[#292D2A]">
                    Front Vehicle Photo (Plate Visible) *
                  </span>
                  <button
                    type="button"
                    onClick={() => {
                      setSocietyForm((p) => ({
                        ...p,
                        vehiclePhotoFile:
                          "nexon_ev_front_plate_sample.jpg (510 KB)",
                      }));
                      setSocietyErrors((p) => ({
                        ...p,
                        vehiclePhotoFile: undefined,
                      }));
                    }}
                    className="text-[11px] font-bold text-[#244B3C] hover:underline"
                  >
                    Use Sample
                  </button>
                </div>
                <label className="flex items-center justify-center gap-2 py-2.5 px-3 rounded-[8px] bg-[#FFFDF9] border border-[#E5E0D7] cursor-pointer hover:border-[#244B3C]">
                  <Camera className="w-4 h-4 text-[#244B3C]" />
                  <span className="truncate font-semibold text-[#292D2A]">
                    {societyForm.vehiclePhotoFile || "Upload front photo..."}
                  </span>
                  <input
                    type="file"
                    accept=".jpg,.jpeg,.png"
                    onChange={(e) =>
                      handleSocietyFileAttach("vehiclePhotoFile", e)
                    }
                    className="hidden"
                  />
                </label>
                {societyErrors.vehiclePhotoFile && (
                  <p className="text-[#B84A43] font-semibold">
                    {societyErrors.vehiclePhotoFile}
                  </p>
                )}
              </div>
            </div>

            <div className="flex items-center justify-between pt-3 border-t border-[#E5E0D7]">
              <button
                type="button"
                onClick={() => setSocietyStep(2)}
                className="px-4 py-2.5 rounded-[8px] border border-[#E5E0D7] text-xs font-bold text-[#292D2A] hover:bg-[#F6F2E9]"
              >
                ← Back to Identity
              </button>
              <button
                type="button"
                onClick={() => {
                  if (validateSocietyVehicleStep()) {
                    setSocietyStep(4);
                  }
                }}
                className="px-6 py-2.5 rounded-[8px] bg-[#244B3C] hover:bg-[#19382F] text-white text-xs font-extrabold flex items-center gap-1.5 transition"
              >
                Review &amp; Submit <ArrowRight className="w-4 h-4" />
              </button>
            </div>
          </div>
        )}

        {societyStep === 4 && (
          <div className="bg-[#FFFDF9] p-6 sm:p-7 rounded-[18px] border border-[#E5E0D7] shadow-sm space-y-5 text-xs">
            <div className="border-b border-[#E5E0D7] pb-3">
              <h2 className="text-base font-extrabold text-[#292D2A]">
                Review &amp; Authenticity Declaration
              </h2>
              <p className="text-[#6F756F]">
                Verify your masked details before submitting to the Society
                Manager queue.
              </p>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              <div className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-1.5">
                <div className="flex items-center justify-between">
                  <span className="font-extrabold text-[#244B3C]">
                    Identity Summary
                  </span>
                  <button
                    type="button"
                    onClick={() => setSocietyStep(2)}
                    className="font-bold text-[#244B3C] hover:underline"
                  >
                    Edit
                  </button>
                </div>
                <p>
                  <strong>Name:</strong> {societyForm.fullLegalName}
                </p>
                <p>
                  <strong>Mobile:</strong> +91 {societyForm.mobileNumber} (OTP
                  Verified)
                </p>
                <p>
                  <strong>Govt ID:</strong> {societyForm.idType} ·{" "}
                  <span className="font-mono">
                    ••••{societyForm.idNumber.slice(-4)}
                  </span>
                </p>
                <p>
                  <strong>Address:</strong> {societyForm.addressLine} (
                  {societyForm.pincode})
                </p>
              </div>

              <div className="p-4 rounded-[12px] bg-[#F6F2E9] border border-[#E5E0D7] space-y-1.5">
                <div className="flex items-center justify-between">
                  <span className="font-extrabold text-[#244B3C]">
                    Vehicle Summary
                  </span>
                  <button
                    type="button"
                    onClick={() => setSocietyStep(3)}
                    className="font-bold text-[#244B3C] hover:underline"
                  >
                    Edit
                  </button>
                </div>
                <p>
                  <strong>Plate:</strong>{" "}
                  <span className="font-mono">{societyForm.regNumber}</span>
                </p>
                <p>
                  <strong>Vehicle:</strong> {societyForm.makeAndModel} (
                  {societyForm.vehicleColor})
                </p>
                <p>
                  <strong>RC Owner:</strong> {societyForm.rcOwnerName} (
                  {societyForm.ownerRelationship})
                </p>
                <p>
                  <strong>Files:</strong> RC &amp; Front Plate Photo attached
                </p>
              </div>
            </div>

            <label className="flex items-center justify-between p-3.5 rounded-[12px] bg-[#E9EFE6]/60 border border-[#A8B7A0] cursor-pointer">
              <div>
                <p className="font-bold text-[#244B3C]">
                  Simulate Instant DigiLocker + VAHAN API Match (Demo Mode)
                </p>
                <p className="text-[#6F756F]">
                  Leave unchecked to test the manual Society Manager Review Queue
                  in Admin Console.
                </p>
              </div>
              <input
                type="checkbox"
                checked={societyForm.useAutoApiCheck}
                onChange={(e) =>
                  setSocietyForm((p) => ({
                    ...p,
                    useAutoApiCheck: e.target.checked,
                  }))
                }
                className="accent-[#244B3C] w-4 h-4"
              />
            </label>

            <label className="flex items-start gap-2.5 cursor-pointer text-[#292D2A]">
              <input
                type="checkbox"
                checked={societyForm.declarationChecked}
                onChange={(e) =>
                  setSocietyForm((p) => ({
                    ...p,
                    declarationChecked: e.target.checked,
                  }))
                }
                className="mt-0.5 accent-[#244B3C] w-4 h-4 shrink-0"
              />
              <span>
                I confirm that all details and documents submitted are genuine
                and belong to me or a vehicle I am authorised to drive inside
                gated societies.
              </span>
            </label>

            <div className="flex items-center justify-between pt-3 border-t border-[#E5E0D7]">
              <button
                type="button"
                onClick={() => setSocietyStep(3)}
                className="px-4 py-2.5 rounded-[8px] border border-[#E5E0D7] text-xs font-bold text-[#292D2A] hover:bg-[#F6F2E9]"
              >
                ← Back to Vehicle
              </button>
              <button
                type="button"
                onClick={handleSubmitSocietyVerification}
                className="px-6 py-2.5 rounded-[8px] bg-[#19382F] hover:bg-[#244B3C] text-white text-xs font-extrabold transition"
              >
                Submit for Verification
              </button>
            </div>
          </div>
        )}

        {societyStep === 5 && (
          <div className="bg-[#FFFDF9] p-7 rounded-[18px] border border-[#E5E0D7] shadow-sm text-center space-y-4">
            <div
              className={`w-14 h-14 rounded-full mx-auto flex items-center justify-center ${
                societyVerifStatus === "VERIFIED"
                  ? "bg-[#E9EFE6] text-[#347A55]"
                  : societyVerifStatus === "PENDING_REVIEW"
                  ? "bg-[#FDF3E3] text-[#B77932]"
                  : "bg-[#FBECEB] text-[#B84A43]"
              }`}
            >
              {societyVerifStatus === "VERIFIED" ? (
                <CheckCircle2 className="w-8 h-8" />
              ) : societyVerifStatus === "PENDING_REVIEW" ? (
                <Clock className="w-8 h-8" />
              ) : (
                <ShieldAlert className="w-8 h-8" />
              )}
            </div>

            <div className="max-w-lg mx-auto space-y-1.5">
              <h2 className="text-xl font-extrabold text-[#292D2A]">
                {societyVerifStatus === "VERIFIED"
                  ? "Identity & Vehicle Verified!"
                  : societyVerifStatus === "PENDING_REVIEW"
                  ? "Verification Under Society Manager Review"
                  : societyVerifStatus === "ACTION_REQUIRED"
                  ? "Action Required: Update Flagged Document"
                  : "Verification Could Not Be Approved"}
              </h2>
              <p className="text-xs text-[#6F756F] leading-relaxed">
                {societyVerifStatus === "VERIFIED"
                  ? `Your vehicle (${societyForm.regNumber}) is approved for gated society entry. Signed QR gate passes are now unlocked, and raw ID/RC images are scheduled for automatic deletion within 7 days.`
                  : societyVerifStatus === "PENDING_REVIEW"
                  ? "Your encrypted submission is in the Society Manager queue (typical turnaround: 2–4 hours). You can switch to the Admin Demo portal to approve or flag it live."
                  : societyVerifStatus === "ACTION_REQUIRED"
                  ? "The Society Manager flagged an item that needs a quick update before approval."
                  : "Your submission was rejected. Contact support if you believe this was an error."}
              </p>
            </div>

            {societyFlaggedReasons.length > 0 && (
              <div className="max-w-md mx-auto p-3 rounded-[10px] bg-[#FBECEB] border border-[#B84A43]/30 text-xs text-[#B84A43] font-semibold">
                Flagged Reason: {societyFlaggedReasons.join(" — ")}
              </div>
            )}

            <div className="flex flex-wrap justify-center gap-3 pt-2">
              {societyVerifStatus === "ACTION_REQUIRED" && (
                <button
                  onClick={() => setSocietyStep(2)}
                  className="px-5 py-2.5 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold"
                >
                  Fix Flagged Details →
                </button>
              )}
              {societyVerifStatus === "PENDING_REVIEW" && (
                <button
                  onClick={() => {
                    onDemoLogin("ADMIN");
                    navigateTo({
                      page: "ADMIN_CONSOLE",
                      tab: "SOCIETY_QUEUE",
                      label: "Admin · Society Entry Queue",
                    });
                  }}
                  className="px-5 py-2.5 rounded-[8px] bg-[#E6BC73] text-[#19382F] text-xs font-extrabold"
                >
                  Open Admin Society Queue (Demo)
                </button>
              )}
              <button
                onClick={() => {
                  setParkingDestinationSubmitted(false);
                  navigateTo({ page: "FIND_PARKING", label: "Find Parking" });
                }}
                className="px-5 py-2.5 rounded-[8px] bg-[#19382F] text-white text-xs font-bold"
              >
                Find Parking
              </button>
              <button
                onClick={() =>
                  navigateTo({
                    page: "CUSTOMER_DASHBOARD",
                    tab: "DASHBOARD",
                    label: "Dashboard",
                  })
                }
                className="px-5 py-2.5 rounded-[8px] border border-[#E5E0D7] text-xs font-bold text-[#292D2A]"
              >
                Go to Dashboard
              </button>
            </div>
          </div>
        )}
      </main>
    );
  }
);

// --- src/App.tsx ---

export default function App() {
  // Navigation & View Tabs
  const [activeView, setActiveView] = useState<AppView>("LANDING");
  const [customerTab, setCustomerTab] = useState<CustomerTab>("DASHBOARD");
  const [hostTab, setHostTab] = useState<HostTab>("DASHBOARD");
  const [adminTab, setAdminTab] = useState<AdminTab>("DASHBOARD");

  // Auth & UI State
  const [currentUser, setCurrentUser] = useState<User | null>(null);
  const [authModalOpen, setAuthModalOpen] = useState(false);
  const [authMode, setAuthMode] = useState<"LOGIN" | "REGISTER">("LOGIN");
  const [showPassword, setShowPassword] = useState(false);
  const [dpdpConsent, setDpdpConsent] = useState(true);
  const [locationConsent, setLocationConsent] = useState(true);
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [sidebarOpenMobile, setSidebarOpenMobile] = useState(false);
  const [stayPreviewOpen, setStayPreviewOpen] = useState(false);
  const [openFaq, setOpenFaq] = useState(0);
  const [toast, setToast] = useState<ToastMessage | null>(null);
  const toastTimerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  // Domain Data State
  const [properties, setProperties] = useState<Property[]>(INITIAL_PROPERTIES);
  const [pendingVerifications, setPendingVerifications] = useState<PendingVerification[]>(
    INITIAL_PENDING_VERIFICATIONS
  );
  const [bookings, setBookings] = useState<Booking[]>(INITIAL_BOOKINGS);
  const [auditLogs, setAuditLogs] = useState<AuditEntry[]>(INITIAL_AUDIT_LOGS);
  const [auditIntegrityStatus, setAuditIntegrityStatus] = useState<
    "VERIFIED" | "TAMPERED" | null
  >(null);

  // Vehicles (EV Garage)
  const [userVehicles, setUserVehicles] = useState<Vehicle[]>(INITIAL_USER_VEHICLES);
  const [activeVehicleId, setActiveVehicleId] = useState("veh-default-nexon");
  const [addVehicleOpen, setAddVehicleOpen] = useState(false);
  const [newVehicleSpecId, setNewVehicleSpecId] = useState("ev-mgzs");
  const [newVehiclePlate, setNewVehiclePlate] = useState("");

  // Active Booking & Reviews / Support
  const [activeBookingId, setActiveBookingId] = useState("bk-1001");
  const [reviewModalBooking, setReviewModalBooking] = useState<Booking | null>(null);
  const [reviewRating, setReviewRating] = useState(5);
  const [reviewText, setReviewText] = useState("");
  const [supportMessage, setSupportMessage] = useState("");

  // Host Onboarding & Pricing
  const [hostPropName, setHostPropName] = useState("");
  const [hostPropType, setHostPropType] = useState<HostType>("HOTEL");
  const [hostLocality, setHostLocality] = useState("Aundh, Pune");
  const [hostRate, setHostRate] = useState<number | string>(40);
  const [hostKwhRate, setHostKwhRate] = useState<number | string>(12);
  const [hostPhotoPreset, setHostPhotoPreset] = useState<"CLEAR" | "BLURRY">("CLEAR");
  const [aiCheckResult, setAiCheckResult] = useState<AiCheckResult | null>(null);
  const [hostPayoutHold, setHostPayoutHold] = useState(true);
  const [eventSurgeEnabled, setEventSurgeEnabled] = useState(true);

  const showToast = useCallback(
    (message: string, type: "success" | "error" = "success") => {
      if (toastTimerRef.current) clearTimeout(toastTimerRef.current);
      setToast({ message, type });
      toastTimerRef.current = setTimeout(() => setToast(null), 3600);
    },
    []
  );

  const appendAudit = useCallback(
    (
      action: string,
      entityId: string,
      details: string,
      actorOverride?: string
    ) => {
      setAuditLogs((prev) => {
        const last = prev[prev.length - 1];
        const prevHash = last ? last.entryHash : GENESIS_AUDIT_HASH;
        const actor = actorOverride || currentUser?.id || "usr-guest";
        const timestamp = new Date().toISOString();
        const entryHash = computeChainHash(
          prevHash,
          actor,
          action,
          entityId,
          timestamp,
          details
        );
        return [
          ...prev,
          {
            seq: prev.length + 1,
            actor,
            action,
            entityId,
            timestamp,
            details,
            prevHash,
            entryHash,
          },
        ];
      });
    },
    [currentUser]
  );

  // Sync property selection ref so history restoration can update checkout selection
  const setSelectedPropertyIdRef = useRef<(id: string) => void>(() => {});

  const applyHistoryEntry = useCallback((entry: HistoryEntry) => {
    setActiveView(entry.page);
    if (entry.page === "CUSTOMER_DASHBOARD" && entry.tab) {
      setCustomerTab(entry.tab as CustomerTab);
    } else if (entry.page === "HOST_PORTAL" && entry.tab) {
      setHostTab(entry.tab as HostTab);
    } else if (entry.page === "ADMIN_CONSOLE" && entry.tab) {
      setAdminTab(entry.tab as AdminTab);
    }
    if (entry.propertyId) setSelectedPropertyIdRef.current(entry.propertyId);
    if (entry.bookingId) setActiveBookingId(entry.bookingId);
  }, []);

  const {
    currentLabel,
    canGoBack,
    canGoForward,
    navigateTo,
    goBack,
    goForward,
  } = useNavHistory(applyHistoryEntry);

  const activeVehicle = useMemo(
    () =>
      userVehicles.find((v) => v.garageId === activeVehicleId) ||
      userVehicles[0],
    [userVehicles, activeVehicleId]
  );

  const activeBooking = useMemo(
    () => bookings.find((b) => b.id === activeBookingId) || bookings[0],
    [bookings, activeBookingId]
  );

  const discovery = useDiscoveryFilters(properties, activeVehicle);

  const checkout = useCheckout({
    activeView,
    properties,
    activeVehicle,
    eventSurgeEnabled,
    navigateTo,
    setBookings,
    setActiveBookingId,
    appendAudit,
    showToast,
  });
  setSelectedPropertyIdRef.current = checkout.setSelectedPropertyId;

  const society = useSocietyVerification({
    currentUser,
    appendAudit,
    showToast,
  });

  const handleDemoLogin = useCallback(
    (role: UserRole) => {
      const user = DEMO_USERS[role];
      setCurrentUser(user);
      setAuthModalOpen(false);
      appendAudit(
        "AUTH_LOGIN",
        user.id,
        `Signed in as ${role} (${user.name})`,
        user.id
      );

      if (role === "CUSTOMER") {
        navigateTo({
          page: "CUSTOMER_DASHBOARD",
          tab: "DASHBOARD",
          label: "Dashboard",
        });
      } else if (role === "HOST") {
        navigateTo({
          page: "HOST_PORTAL",
          tab: "DASHBOARD",
          label: "Host Dashboard",
        });
      } else {
        navigateTo({
          page: "ADMIN_CONSOLE",
          tab: "DASHBOARD",
          label: "Admin Overview",
        });
      }
      showToast(`Signed in as ${user.name} (${role})`);
    },
    [appendAudit, navigateTo, showToast]
  );

  const handleLogout = useCallback(() => {
    setCurrentUser(null);
    navigateTo({ page: "LANDING", label: "Home" });
    showToast("Signed out safely.");
  }, [navigateTo, showToast]);

  const handleOpenAuth = useCallback((mode: "LOGIN" | "REGISTER") => {
    setAuthMode(mode);
    setAuthModalOpen(true);
  }, []);

  const handleRegisterSuccess = useCallback(() => {
    setCurrentUser(DEMO_USERS.CUSTOMER);
    setAuthModalOpen(false);
    society.setSocietyStep(1);
    appendAudit(
      "AUTH_REGISTER",
      "usr-aarav",
      "New driver registered with DPDP consent; routed to Society Entry Verification",
      "usr-aarav"
    );
    navigateTo({
      page: "SOCIETY_VERIFICATION",
      label: "Society Entry Verification",
    });
    showToast("Account created! Complete Society Entry Verification next.");
  }, [appendAudit, navigateTo, showToast, society]);

  // Memoized LightPuneMap callbacks to preserve React.memo optimization
  const handleViewParkOnlyDetails = useCallback(
    (p: Property) => checkout.openPropertyCheckout(p, "PARK_ONLY"),
    [checkout]
  );

  const handleViewParkChargeDetails = useCallback(
    (p: Property) => checkout.openPropertyCheckout(p, "PARK_CHARGE"),
    [checkout]
  );

  // QR & Simulated OCPP Callbacks
  const handleSimulateQrScan = useCallback(() => {
    if (!activeBooking) return;
    if (activeBooking.qrUsedAt) {
      showToast(
        "QR token already consumed (replay protection active).",
        "error"
      );
      appendAudit(
        "QR_REPLAY_BLOCKED",
        activeBooking.ref,
        "Duplicate QR scan rejected"
      );
      return;
    }
    const nowLabel = new Date().toLocaleTimeString([], {
      hour: "2-digit",
      minute: "2-digit",
    });
    setBookings((prev) =>
      prev.map((b) =>
        b.id === activeBooking.id
          ? { ...b, status: "CHECKED_IN", qrUsedAt: `${nowLabel} IST` }
          : b
      )
    );
    appendAudit(
      "QR_GATE_VERIFIED",
      activeBooking.ref,
      `HMAC-SHA256 verified at gate; Bay ${activeBooking.slotCode} unlocked`
    );
    showToast(`Gate Unlocked! Checked into Bay ${activeBooking.slotCode}.`);
  }, [activeBooking, appendAudit, showToast]);

  const handleStartCharging = useCallback(
    (bk: Booking) => {
      setBookings((prev) =>
        prev.map((b) => (b.id === bk.id ? { ...b, status: "CHARGING" } : b))
      );
      appendAudit(
        "OCPP_SIM_START",
        bk.ref,
        "Simulated OCPP 1.6J StartTransaction initiated"
      );
      showToast("Simulated OCPP 1.6J charging session started.");
    },
    [appendAudit, showToast]
  );

  const handleStopCharging = useCallback(
    (bk: Booking, deliveredKwh: number) => {
      setBookings((prev) =>
        prev.map((b) => (b.id === bk.id ? { ...b, status: "COMPLETED" } : b))
      );
      appendAudit(
        "OCPP_SIM_STOP",
        bk.ref,
        `Session completed: ${deliveredKwh} kWh delivered`
      );
      showToast(`Session stopped. ${deliveredKwh} kWh delivered.`);
    },
    [appendAudit, showToast]
  );

  const handleRequireGateScan = useCallback(() => {
    showToast("Please scan QR at gate before starting charger.", "error");
  }, [showToast]);

  const handleDownloadPass = useCallback(
    (bk: Booking) => {
      showToast(`Pass ${bk.ref} downloaded (Demo).`);
    },
    [showToast]
  );

  const handleReportBlockedBay = useCallback(
    (bk: Booking) => {
      appendAudit(
        "ICE_BLOCKAGE_REPORTED",
        bk.ref,
        `Driver reported unauthorised vehicle in Bay ${bk.slotCode}`
      );
      showToast(
        "Host security alerted! 100% penalty-free refund unlocked.",
        "error"
      );
    },
    [appendAudit, showToast]
  );

  const handleCancelBooking = useCallback(
    (bk: Booking) => {
      setBookings((prev) =>
        prev.map((b) => (b.id === bk.id ? { ...b, status: "CANCELLED" } : b))
      );
      appendAudit(
        "BOOKING_CANCELLED",
        bk.ref,
        `100% policy refund of ₹${bk.totalAmount} initiated via Razorpay Sandbox`
      );
      showToast(
        `Booking ${bk.ref} cancelled. Full ₹${bk.totalAmount} refund queued.`
      );
    },
    [appendAudit, showToast]
  );

  const handleRunAiPhotoCheck = useCallback(() => {
    if (hostPhotoPreset === "BLURRY") {
      setAiCheckResult({
        passed: false,
        score: 42,
        flags: ["LOW_RESOLUTION", "BLURRY_BAY_LINES", "CHARGER_NOT_VISIBLE"],
        note: "Mock AI Vision flagged photo quality. Re-upload a clear daylight bay photo.",
      });
    } else {
      setAiCheckResult({
        passed: true,
        score: 94,
        flags: [
          "CLEAR_BAY_LINES",
          "EV_CHARGER_DETECTED",
          "COVERED_ROOF_VERIFIED",
        ],
        note: "Mock AI Vision passed with high confidence. Ready for Admin KYC queue.",
      });
    }
  }, [hostPhotoPreset]);

  const handleSubmitHostProperty = useCallback(
    (e: React.FormEvent) => {
      e.preventDefault();
      if (!hostPropName.trim()) return;
      const newItem: PendingVerification = {
        id: `ver-${Date.now()}`,
        propertyName: hostPropName.trim(),
        hostName: currentUser?.name || "Priya Deshmukh Hospitality",
        hostType: hostPropType,
        locality: hostLocality,
        address: `${hostLocality}, Maharashtra 411007`,
        baseHourlyRate: Number(hostRate),
        ratePerKwh: Number(hostKwhRate),
        connectors: ["TYPE2", "CCS2"],
        powerKw: 11.0,
        covered: true,
        aiFlags: aiCheckResult?.flags || ["PENDING_MANUAL_CHECK"],
        aiScore: aiCheckResult?.score || 85,
        submittedAt: "Just now",
        status: "PENDING_VERIFICATION",
        image:
          "https://images.unsplash.com/photo-1590674899484-d5640e854abe?auto=format&fit=crop&w=900&q=80",
      };
      setPendingVerifications((prev) => [newItem, ...prev]);
      appendAudit(
        "HOST_PROPERTY_SUBMITTED",
        newItem.id,
        `Submitted ${newItem.propertyName} (AI Score: ${newItem.aiScore}/100)`
      );
      setHostPropName("");
      setAiCheckResult(null);
      showToast("Property submitted to Admin Verification Queue!");
    },
    [
      hostPropName,
      currentUser,
      hostPropType,
      hostLocality,
      hostRate,
      hostKwhRate,
      aiCheckResult,
      appendAudit,
      showToast,
    ]
  );

  const handleAdminVerifyDecision = useCallback(
    (item: PendingVerification, decision: "APPROVE" | "REJECT") => {
      // Fail-closed RBAC: reject when not authenticated or not ADMIN.
      // Production must enforce JWT + server-side RBAC on every mutation.
      if (!currentUser || currentUser.role !== "ADMIN") {
        showToast(
          "Unauthorized: Admin role required for property verification.",
          "error"
        );
        appendAudit(
          "RBAC_DENIED",
          item?.id || "unknown",
          `Non-admin attempted property ${decision} (actor=${
            currentUser?.id || "null"
          })`
        );
        return;
      }
      setPendingVerifications((prev) => prev.filter((v) => v.id !== item.id));
      if (decision === "APPROVE") {
        const approvedProp: Property = {
          id: `prop-${Date.now()}`,
          name: item.propertyName,
          hostType: item.hostType,
          locality: item.locality,
          address: item.address,
          distanceKm: 1.9,
          rating: 4.8,
          reviewCount: 1,
          chargeConfidence: item.aiScore,
          baseHourlyRate: item.baseHourlyRate,
          ratePerKwh: item.ratePerKwh,
          hasParking: true,
          hasCharging: true,
          connectors: item.connectors,
          powerKw: item.powerKw,
          covered: item.covered,
          security24x7: true,
          stayBundlePreview: item.hostType === "HOTEL",
          solarWindow: "10:00 – 16:00",
          complementaryWindow: "Verified Pilot Schedule",
          status: "APPROVED",
          mapX: 44,
          mapY: 50,
          slots: [
            {
              id: `slot-${Date.now()}`,
              code: "EV-01",
              type: "EV_BAY",
              status: "AVAILABLE",
            },
          ],
          image: item.image,
          gallery: [item.image],
          reviews: [],
        };
        setProperties((prev) => [approvedProp, ...prev]);
        appendAudit(
          "ADMIN_PROPERTY_APPROVED",
          item.id,
          `Approved ${item.propertyName} — now live in Pune Discovery`
        );
        showToast(`${item.propertyName} approved and published live!`);
      } else {
        appendAudit(
          "ADMIN_PROPERTY_REJECTED",
          item.id,
          `Rejected ${item.propertyName} for photo/KYC remediation`
        );
        showToast(`${item.propertyName} rejected and host notified.`, "error");
      }
    },
    [currentUser, appendAudit, showToast]
  );

  const handleTogglePayoutHold = useCallback(() => {
    if (!currentUser || currentUser.role !== "ADMIN") {
      showToast("Unauthorized: Admin role required.", "error");
      appendAudit(
        "RBAC_DENIED",
        "host-baner",
        `Non-admin attempted payout hold toggle (actor=${
          currentUser?.id || "null"
        })`
      );
      return;
    }
    setHostPayoutHold((v) => !v);
    appendAudit(
      "PAYOUT_HOLD_TOGGLED",
      "host-baner",
      `Host payout hold set to ${!hostPayoutHold}`
    );
    showToast("Host payout hold status updated.");
  }, [currentUser, hostPayoutHold, appendAudit, showToast]);

  const handleVerifyAuditChain = useCallback(() => {
    const valid = verifyAuditChain(auditLogs);
    setAuditIntegrityStatus(valid ? "VERIFIED" : "TAMPERED");
    showToast(
      valid
        ? `All ${auditLogs.length} demo hash-chain entries verified intact (checksum).`
        : "Hash-chain integrity mismatch detected!",
      valid ? "success" : "error"
    );
  }, [auditLogs, showToast]);

  const handleSubmitSupport = useCallback(
    (e: React.FormEvent) => {
      e.preventDefault();
      if (!supportMessage.trim()) return;
      appendAudit(
        "SUPPORT_TICKET",
        "HELP_DESK",
        `Support ticket: "${supportMessage.slice(0, 60)}"`
      );
      setSupportMessage("");
      showToast("Support ticket submitted and logged to Pune ops queue.");
    },
    [supportMessage, appendAudit, showToast]
  );

  const handleToggleLocationConsent = useCallback(
    (checked: boolean) => {
      setLocationConsent(checked);
      appendAudit(
        "CONSENT_UPDATED",
        currentUser?.id || "usr-aarav",
        `Location history consent set to ${checked}`
      );
      showToast("DPDP consent preference updated and logged.");
    },
    [currentUser, appendAudit, showToast]
  );

  const handleSaveVehicle = useCallback(() => {
    const spec =
      INDIAN_EV_CATALOG.find((e) => e.id === newVehicleSpecId) ||
      INDIAN_EV_CATALOG[0];
    const rawPlate = newVehiclePlate.trim();
    const plate = rawPlate ? normalizePlate(rawPlate) : "MH14EV9021";
    if (rawPlate && !validateIndianPlate(plate)) {
      showToast(
        "Enter a valid Indian RTO plate (e.g., MH14EV9021 or 24BH1234AB).",
        "error"
      );
      return;
    }
    const garageId = generateGarageId();
    setUserVehicles((prev) => [
      ...prev,
      { ...spec, garageId, plate, isDefault: false },
    ]);
    setActiveVehicleId(garageId);
    setNewVehiclePlate("");
    setAddVehicleOpen(false);
    appendAudit(
      "VEHICLE_ADDED",
      garageId,
      `Added ${spec.make} ${spec.model} (plate encrypted, garageId=${garageId})`
    );
    showToast(`${spec.make} ${spec.model} added and set as active EV.`);
  }, [newVehicleSpecId, newVehiclePlate, appendAudit, showToast]);

  const handleSubmitReview = useCallback(() => {
    if (!reviewModalBooking) return;
    appendAudit(
      "REVIEW_SUBMITTED",
      reviewModalBooking.ref,
      `Submitted ${reviewRating}-star review; Charge-Confidence updated`
    );
    setReviewText("");
    setReviewModalBooking(null);
    showToast(
      "Thank you! Your feedback updated the hub's Charge-Confidence Score."
    );
  }, [reviewModalBooking, reviewRating, appendAudit, showToast]);

  const handleCloseMobileSidebar = useCallback(
    () => setSidebarOpenMobile(false),
    []
  );

  const pendingSocietyCount = useMemo(
    () =>
      society.societySubmissions.filter((s) => s.status === "PENDING_REVIEW")
        .length,
    [society.societySubmissions]
  );

  const isAppShellView = activeView !== "LANDING";

  return (
    <div
      className="min-h-screen flex flex-col bg-[#F6F2E9] text-[#292D2A]"
      style={{ fontFamily: "'Manrope', Inter, system-ui, sans-serif" }}
    >
      <style>{`.font-editorial { font-family: "DM Serif Display", Georgia, serif; }`}</style>

      {/* TOAST NOTIFICATION */}
      {toast && (
        <div className="fixed bottom-5 right-5 z-50 max-w-md">
          <div
            className={`flex items-center gap-2.5 px-4 py-3 rounded-[12px] shadow-xl border text-sm font-semibold ${
              toast.type === "error"
                ? "bg-[#B84A43] border-[#B84A43] text-white"
                : "bg-[#19382F] border-[#244B3C] text-white"
            }`}
          >
            {toast.type === "error" ? (
              <AlertTriangle className="w-4 h-4 shrink-0 text-[#E6BC73]" />
            ) : (
              <CheckCircle2 className="w-4 h-4 shrink-0 text-[#E6BC73]" />
            )}
            <span>{toast.message}</span>
          </div>
        </div>
      )}

      {/* 1. PUBLIC LANDING PAGE */}
      {!isAppShellView && (
        <LandingPage
          searchQuery={discovery.searchQuery}
          setSearchQuery={discovery.setSearchQuery}
          needCharging={discovery.needCharging}
          setNeedCharging={discovery.setNeedCharging}
          openFaq={openFaq}
          setOpenFaq={setOpenFaq}
          mobileMenuOpen={mobileMenuOpen}
          setMobileMenuOpen={setMobileMenuOpen}
          setParkingDestination={discovery.setParkingDestination}
          setParkingDestinationSubmitted={
            discovery.setParkingDestinationSubmitted
          }
          navigateTo={navigateTo}
          onDemoLogin={handleDemoLogin}
          onOpenAuth={handleOpenAuth}
          onOpenStayPreview={() => setStayPreviewOpen(true)}
          canGoBack={canGoBack}
          canGoForward={canGoForward}
          goBack={goBack}
          goForward={goForward}
          currentLabel={currentLabel}
        />
      )}

      {/* 2. UNIFIED DEEP EVERGREEN LEFT-SIDEBAR APP SHELL */}
      {isAppShellView && (
        <div className="flex-1 flex min-h-screen bg-[#F6F2E9]">
          <DashboardSidebar
            isMobileDrawer={false}
            activeView={activeView}
            customerTab={customerTab}
            hostTab={hostTab}
            adminTab={adminTab}
            activeBookingId={activeBookingId}
            societyVerifStatus={society.societyVerifStatus}
            pendingSocietyCount={pendingSocietyCount}
            navigateTo={navigateTo}
            onDemoLogin={handleDemoLogin}
            onLogout={handleLogout}
            onCloseMobile={handleCloseMobileSidebar}
          />

          {sidebarOpenMobile && (
            <div className="fixed inset-0 z-50 md:hidden flex">
              <div
                className="fixed inset-0 bg-black/50"
                onClick={handleCloseMobileSidebar}
              />
              <div className="relative z-10 h-full">
                <DashboardSidebar
                  isMobileDrawer={true}
                  activeView={activeView}
                  customerTab={customerTab}
                  hostTab={hostTab}
                  adminTab={adminTab}
                  activeBookingId={activeBookingId}
                  societyVerifStatus={society.societyVerifStatus}
                  pendingSocietyCount={pendingSocietyCount}
                  navigateTo={navigateTo}
                  onDemoLogin={handleDemoLogin}
                  onLogout={handleLogout}
                  onCloseMobile={handleCloseMobileSidebar}
                />
              </div>
            </div>
          )}

          <div className="flex-1 flex flex-col min-w-0">
            {/* Mobile Top Header */}
            <div className="md:hidden h-14 px-4 bg-[#19382F] text-white flex items-center justify-between gap-2 sticky top-0 z-30">
              <div className="flex items-center gap-2">
                <button
                  onClick={() => setSidebarOpenMobile(true)}
                  className="p-1.5 rounded-[8px] bg-white/10"
                  aria-label="Open menu"
                >
                  <Menu className="w-5 h-5" />
                </button>
                <ParkVoltLogo light />
              </div>
              <NavHistoryControls
                variant="dark"
                canGoBack={canGoBack}
                canGoForward={canGoForward}
                goBack={goBack}
                goForward={goForward}
                currentLabel={currentLabel}
              />
            </div>

            {/* Desktop Top Bar with Back/Forward & Breadcrumb */}
            <div className="hidden md:flex items-center justify-between px-7 py-2.5 bg-[#FFFDF9]/90 border-b border-[#E5E0D7]">
              <NavHistoryControls
                variant="light"
                showBreadcrumb
                canGoBack={canGoBack}
                canGoForward={canGoForward}
                goBack={goBack}
                goForward={goForward}
                currentLabel={currentLabel}
              />
              <div className="flex items-center gap-3">
                <span className="text-[11px] font-semibold text-[#6F756F]">
                  Navigate:{" "}
                  <kbd className="px-1.5 py-0.5 rounded bg-[#F6F2E9] border border-[#E5E0D7] font-mono text-[10px]">
                    Alt+←
                  </kbd>{" "}
                  /{" "}
                  <kbd className="px-1.5 py-0.5 rounded bg-[#F6F2E9] border border-[#E5E0D7] font-mono text-[10px]">
                    Alt+→
                  </kbd>
                </span>
                {!currentUser && (
                  <button
                    onClick={() => handleOpenAuth("LOGIN")}
                    className="px-3 py-1 rounded-[8px] bg-[#244B3C] text-white text-xs font-bold hover:bg-[#19382F] transition"
                  >
                    Sign In
                  </button>
                )}
              </div>
            </div>

            {activeView === "CUSTOMER_DASHBOARD" && (
              <CustomerDashboardPage
                currentUser={currentUser}
                customerTab={customerTab}
                societyVerifStatus={society.societyVerifStatus}
                setSocietyStep={society.setSocietyStep}
                searchQuery={discovery.searchQuery}
                setSearchQuery={discovery.setSearchQuery}
                setParkingDestination={discovery.setParkingDestination}
                setParkingDestinationSubmitted={
                  discovery.setParkingDestinationSubmitted
                }
                bookings={bookings}
                bothAvailableHubs={discovery.bothAvailableHubs}
                approvedProperties={discovery.approvedProperties}
                selectedMapPropId={discovery.selectedMapPropId}
                setSelectedMapPropId={discovery.setSelectedMapPropId}
                openPropertyCheckout={checkout.openPropertyCheckout}
                onCancelBooking={handleCancelBooking}
                onOpenReviewModal={setReviewModalBooking}
                userVehicles={userVehicles}
                activeVehicle={activeVehicle}
                setActiveVehicleId={setActiveVehicleId}
                onOpenAddVehicle={() => setAddVehicleOpen(true)}
                properties={properties}
                supportMessage={supportMessage}
                setSupportMessage={setSupportMessage}
                onSubmitSupport={handleSubmitSupport}
                dpdpConsent={dpdpConsent}
                setDpdpConsent={setDpdpConsent}
                locationConsent={locationConsent}
                onToggleLocationConsent={handleToggleLocationConsent}
                navigateTo={navigateTo}
                showToast={showToast}
              />
            )}

            {activeView === "FIND_PARKING" && (
              <FindParkingPage
                parkingDestination={discovery.parkingDestination}
                setParkingDestination={discovery.setParkingDestination}
                parkingDestinationSubmitted={
                  discovery.parkingDestinationSubmitted
                }
                setParkingDestinationSubmitted={
                  discovery.setParkingDestinationSubmitted
                }
                parkingArrivalLabel={discovery.parkingArrivalLabel}
                setParkingArrivalLabel={discovery.setParkingArrivalLabel}
                sortBy={discovery.sortBy}
                setSortBy={discovery.setSortBy}
                maxPrice={discovery.maxPrice}
                setMaxPrice={discovery.setMaxPrice}
                coveredOnly={discovery.coveredOnly}
                setCoveredOnly={discovery.setCoveredOnly}
                resetParkingFilters={discovery.resetParkingFilters}
                parkingResults={discovery.parkingResults}
                properties={properties}
                bothAvailableHubs={discovery.bothAvailableHubs}
                selectedMapPropId={discovery.selectedMapPropId}
                setSelectedMapPropId={discovery.setSelectedMapPropId}
                openPropertyCheckout={checkout.openPropertyCheckout}
                onViewParkOnlyDetails={handleViewParkOnlyDetails}
                navigateTo={navigateTo}
              />
            )}

            {activeView === "FIND_CHARGING" && (
              <FindChargingPage
                activeVehicle={activeVehicle}
                searchQuery={discovery.searchQuery}
                setSearchQuery={discovery.setSearchQuery}
                chargingPowerFilter={discovery.chargingPowerFilter}
                setChargingPowerFilter={discovery.setChargingPowerFilter}
                selectedConnectors={discovery.selectedConnectors}
                setSelectedConnectors={discovery.setSelectedConnectors}
                compatibleOnly={discovery.compatibleOnly}
                setCompatibleOnly={discovery.setCompatibleOnly}
                solarOnlyFilter={discovery.solarOnlyFilter}
                setSolarOnlyFilter={discovery.setSolarOnlyFilter}
                resetChargingFilters={discovery.resetChargingFilters}
                chargingResults={discovery.chargingResults}
                bothAvailableHubs={discovery.bothAvailableHubs}
                isCompatible={discovery.isCompatible}
                selectedMapPropId={discovery.selectedMapPropId}
                setSelectedMapPropId={discovery.setSelectedMapPropId}
                openPropertyCheckout={checkout.openPropertyCheckout}
                onViewParkChargeDetails={handleViewParkChargeDetails}
                setParkingDestinationSubmitted={
                  discovery.setParkingDestinationSubmitted
                }
                navigateTo={navigateTo}
              />
            )}

            {activeView === "CHECKOUT" && checkout.selectedProperty && (
              <CheckoutPage
                selectedProperty={checkout.selectedProperty}
                holdSecondsLeft={checkout.holdSecondsLeft}
                checkoutMode={checkout.checkoutMode}
                setCheckoutMode={checkout.setCheckoutMode}
                checkoutDuration={checkout.checkoutDuration}
                setCheckoutDuration={checkout.setCheckoutDuration}
                checkoutKwh={checkout.checkoutKwh}
                setCheckoutKwh={checkout.setCheckoutKwh}
                eventSurgeEnabled={eventSurgeEnabled}
                pricing={checkout.pricing}
                paymentMethod={checkout.paymentMethod}
                setPaymentMethod={checkout.setPaymentMethod}
                isPaying={checkout.isPaying}
                onConfirmPayment={checkout.handleConfirmPayment}
              />
            )}

            {activeView === "QR_SESSION" && activeBooking && (
              <QrSessionPage
                activeBooking={activeBooking}
                onSimulateQrScan={handleSimulateQrScan}
                onDownloadPass={handleDownloadPass}
                onReportBlockedBay={handleReportBlockedBay}
                onStartCharging={handleStartCharging}
                onStopCharging={handleStopCharging}
                onRequireGateScan={handleRequireGateScan}
              />
            )}

            {activeView === "HOST_PORTAL" && (
              <HostPortalPage
                hostTab={hostTab}
                hostPayoutHold={hostPayoutHold}
                hostPropName={hostPropName}
                setHostPropName={setHostPropName}
                hostPropType={hostPropType}
                setHostPropType={setHostPropType}
                hostLocality={hostLocality}
                setHostLocality={setHostLocality}
                hostRate={hostRate}
                setHostRate={setHostRate}
                hostKwhRate={hostKwhRate}
                setHostKwhRate={setHostKwhRate}
                hostPhotoPreset={hostPhotoPreset}
                setHostPhotoPreset={setHostPhotoPreset}
                aiCheckResult={aiCheckResult}
                onRunAiPhotoCheck={handleRunAiPhotoCheck}
                onSubmitHostProperty={handleSubmitHostProperty}
                eventSurgeEnabled={eventSurgeEnabled}
                setEventSurgeEnabled={setEventSurgeEnabled}
              />
            )}

            {activeView === "ADMIN_CONSOLE" && (
              <AdminConsolePage
                currentUser={currentUser}
                adminTab={adminTab}
                hostPayoutHold={hostPayoutHold}
                onTogglePayoutHold={handleTogglePayoutHold}
                properties={properties}
                pendingVerifications={pendingVerifications}
                bookings={bookings}
                auditLogs={auditLogs}
                onAdminVerifyDecision={handleAdminVerifyDecision}
                societySubmissions={society.societySubmissions}
                selectedSocietyReviewId={society.selectedSocietyReviewId}
                setSelectedSocietyReviewId={society.setSelectedSocietyReviewId}
                managerChecklist={society.managerChecklist}
                setManagerChecklist={society.setManagerChecklist}
                selectedActionReason={society.selectedActionReason}
                setSelectedActionReason={society.setSelectedActionReason}
                managerDecisionNote={society.managerDecisionNote}
                setManagerDecisionNote={society.setManagerDecisionNote}
                onSocietyManagerDecision={society.handleSocietyManagerDecision}
                auditIntegrityStatus={auditIntegrityStatus}
                onVerifyAuditChain={handleVerifyAuditChain}
              />
            )}

            {activeView === "SOCIETY_VERIFICATION" && (
              <SocietyVerificationPage
                currentUser={currentUser}
                societyStep={society.societyStep}
                setSocietyStep={society.setSocietyStep}
                societyVerifStatus={society.societyVerifStatus}
                setSocietyVerifStatus={society.setSocietyVerifStatus}
                societyConsentChecked={society.societyConsentChecked}
                setSocietyConsentChecked={society.setSocietyConsentChecked}
                showPrivacyDrawer={society.showPrivacyDrawer}
                setShowPrivacyDrawer={society.setShowPrivacyDrawer}
                societyForm={society.societyForm}
                setSocietyForm={society.setSocietyForm}
                societyErrors={society.societyErrors}
                setSocietyErrors={society.setSocietyErrors}
                societyFlaggedReasons={society.societyFlaggedReasons}
                validateSocietyIdentityStep={
                  society.validateSocietyIdentityStep
                }
                validateSocietyVehicleStep={society.validateSocietyVehicleStep}
                handleSocietyFileAttach={society.handleSocietyFileAttach}
                handleSubmitSocietyVerification={
                  society.handleSubmitSocietyVerification
                }
                setParkingDestinationSubmitted={
                  discovery.setParkingDestinationSubmitted
                }
                navigateTo={navigateTo}
                onDemoLogin={handleDemoLogin}
                appendAudit={appendAudit}
                showToast={showToast}
              />
            )}
          </div>
        </div>
      )}

      {/* 3. MODALS */}
      <AuthModal
        open={authModalOpen}
        authMode={authMode}
        setAuthMode={setAuthMode}
        showPassword={showPassword}
        setShowPassword={setShowPassword}
        dpdpConsent={dpdpConsent}
        setDpdpConsent={setDpdpConsent}
        onClose={() => setAuthModalOpen(false)}
        onDemoLogin={handleDemoLogin}
        onRegisterSuccess={handleRegisterSuccess}
      />

      <StayPreviewModal
        open={stayPreviewOpen}
        onClose={() => setStayPreviewOpen(false)}
        onInspectBaner={() => {
          setStayPreviewOpen(false);
          checkout.openPropertyCheckout(properties[0], "PARK_CHARGE");
        }}
      />

      <AddVehicleModal
        open={addVehicleOpen}
        newVehicleSpecId={newVehicleSpecId}
        setNewVehicleSpecId={setNewVehicleSpecId}
        newVehiclePlate={newVehiclePlate}
        setNewVehiclePlate={setNewVehiclePlate}
        onClose={() => setAddVehicleOpen(false)}
        onSave={handleSaveVehicle}
      />

      <ReviewModal
        booking={reviewModalBooking}
        reviewRating={reviewRating}
        setReviewRating={setReviewRating}
        reviewText={reviewText}
        setReviewText={setReviewText}
        onClose={() => setReviewModalBooking(null)}
        onSubmit={handleSubmitReview}
      />
    </div>
  );
}
