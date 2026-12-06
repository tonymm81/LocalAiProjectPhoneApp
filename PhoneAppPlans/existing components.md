We have working prompt view in /components/promptwindow.tsx:

import React, { useState } from "react";
import { View, Text, TextInput, TouchableOpacity, ScrollView, StyleSheet } from "react-native";
import { pick, types } from '@react-native-documents/picker';
import { useLocalAI } from "../hooks/useLocalAI";
import RNFS from 'react-native-fs';


export default function PromptWindow({ navigation }: any) {
    const [prompt, setPrompt] = useState("");
    const { result, loading, error, sendPrompt, reset, requestId
    } = useLocalAI();

   async function handleUpload() {
    try {
        const file = await pick({
    type: [types.plainText],
});

        const content = await RNFS.readFile(
            file[0].uri,
            'utf8'
        );

        setPrompt(content.slice(0, 2000));
    } catch (err) {
        

        console.error(err);
    }
}
    return (
        <View style={styles.container}> {/* Prompt input */}
            <Text style={styles.label}>Enter Prompt</Text>
            <TextInput style={styles.input} placeholder="Type your prompt..." placeholderTextColor="#555" value={prompt} onChangeText={setPrompt} multiline />
            {/* Buttons */}
            <View style={styles.buttonRow}>
                <TouchableOpacity style={styles.sendButton} onPress={() => sendPrompt(prompt)} disabled={loading} >
                    <Text style={styles.sendButtonText}> {loading ? "Sending..." : "Send Prompt"}
                    </Text>
                </TouchableOpacity>
                <TouchableOpacity style={styles.uploadButton} onPress={handleUpload} >
                    <Text style={styles.uploadButtonText}>Upload File</Text>
                </TouchableOpacity>
                <TouchableOpacity style={styles.cancelButton} onPress={reset} >
                    <Text style={styles.cancelButtonText}>Reset</Text>
                </TouchableOpacity>
            </View>
            {/* Result */}
            <Text style={styles.sectionTitle}>Agent Response</Text>
            <ScrollView style={styles.resultBox}>
                <Text style={styles.resultText}> {result || "Ready. Enter a prompt or upload a file."}
                </Text>
            </ScrollView> {/* Show Analytics button */}
            {requestId && !loading && (
                <TouchableOpacity style={styles.analyticsButton} onPress={() => navigation.navigate("Analytics", { requestId })} >
                    <Text style={styles.analyticsButtonText}>Show Analytics</Text>
                </TouchableOpacity>)} {error ?
                    <Text style={styles.errorText}>{error}</Text> : null}
        </View>);

}
const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: "#0f1115", padding: 16 },
    label: { color: "#9aa6b2", marginBottom: 6, fontSize: 14 },
    input: {
        backgroundColor: "#1b1f24", color: "#e6eef6",
        padding: 12, borderRadius: 8, minHeight: 80, textAlignVertical: "top", marginBottom: 12
    },
    buttonRow: { flexDirection: "row", marginBottom: 12 },
    sendButton: { backgroundColor: "#4fb0ff", paddingVertical: 10, paddingHorizontal: 14, borderRadius: 6, marginRight: 8 },
    sendButtonText: { color: "#0b1220", fontWeight: "bold" },
    uploadButton: { backgroundColor: "#333", paddingVertical: 10, paddingHorizontal: 14, borderRadius: 6, marginRight: 8 },
    uploadButtonText: { color: "#e6eef6" },

    cancelButton: {
        backgroundColor: "#b03a3a",
        paddingVertical: 10,
        paddingHorizontal: 14,
        borderRadius: 6
    },
    cancelButtonText: {
        color: "#fff"
    },
    sectionTitle: {
        color: "#9aa6b2",
        marginTop: 10,
        marginBottom: 6,
        fontSize: 14
    },
    resultBox: {
        backgroundColor: "#121417",
        padding: 12,
        borderRadius: 8,
        flex: 1
    },
    resultText: {
        color: "#e6eef6",
        fontSize: 15,
        lineHeight: 22
    },
    analyticsButton: {
        backgroundColor: "#4fb0ff",
        padding: 12,
        borderRadius: 8,
        marginTop: 12
    },
    analyticsButtonText: {
        color: "#0b1220",
        fontWeight: "bold",
        textAlign: "center"
    },
    errorText: {
        color: "#ff6b6b",
        marginTop: 10
    }
});

We have also analytics window /components/analytics.tsx:

import React, { useEffect, useState } from "react";
import { View, Text, ScrollView, TouchableOpacity, StyleSheet } from "react-native";
import { fetchAnalytics } from "../services/api";

export default function Analytics({ route, navigation }: any) {
    const { requestId } = route.params;
    const [analyticsText, setAnalyticsText] = useState("Loading analytics...");
    const [error, setError] = useState("");

    useEffect(() => {
        async function load() {

            try {
                const data = await fetchAnalytics(requestId); // Build analytics text (simple version — hook already does heavy parsing) 
                const summary = data.summary || {};
                const events = data.events || [];
                const lines: string[] = [];
                lines.push(`Request ID: ${summary.request_id}`);
                lines.push(`Model: ${summary.model}`);
                lines.push(`Latency ms: ${summary.latency_ms}`);
                lines.push(`Tokens: ${summary.tokens}`);
                lines.push(`Start: ${summary.start_ts}`);
                lines.push(`End: ${summary.end_ts}`);
                lines.push("");
                lines.push("Events (last 10):");
                for (
                    const ev of events.slice(-10)) {
                    const short = ev.raw_line?.slice(0, 200) || ""; lines.push(`${ev.ts} | ${short}`);
                }
                setAnalyticsText(lines.join("\n"));
            }
            catch (err: any) {
                setError("Failed to load analytics");
                setAnalyticsText("");
            }
        } load();
    }, [requestId]);
    return (
        <View style={styles.container}>
            <Text style={styles.title}>Analytics</Text>
            <ScrollView style={styles.box}>
                <Text style={styles.text}> {analyticsText || "No analytics available."} </Text>
            </ScrollView> {error ?
                <Text style={styles.error}>{error}</Text> : null}
            <TouchableOpacity style={styles.backButton} onPress={() => navigation.goBack()} >
                <Text style={styles.backButtonText}>Back</Text>
            </TouchableOpacity>
        </View>);
}
const styles = StyleSheet.create({
     container: { flex: 1, backgroundColor: "#0f1115", padding: 16 }, 
     title: { color: "#e6eef6", fontSize: 20, fontWeight: "bold", marginBottom: 12 }, 
     box: { backgroundColor: "#121417", padding: 12, borderRadius: 8, flex: 1 }, 
     text: { color: "#9aa6b2", fontSize: 14, lineHeight: 20 }, 
     error: { color: "#ff6b6b", marginTop: 10 }, 
     backButton: { backgroundColor: "#4fb0ff", padding: 12, borderRadius: 8, marginTop: 12 }, 
     backButtonText: { color: "#0b1220", fontWeight: "bold", textAlign: "center" }
     }
    );